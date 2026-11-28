# [RxDB](https://rxdb.info) - Replication with [Laravel Orion](https://tailflow.github.io/laravel-orion-docs)

[![Build Status](https://github.com/serenysoft/rxdb-orion/actions/workflows/test.yml/badge.svg)](https://github.com/serenysoft/rxdb-orion/actions/workflows/test.yml)
[![codecov](https://codecov.io/gh/serenysoft/rxdb-orion/branch/master/graph/badge.svg?token=GANBHB4ZHS)](https://codecov.io/gh/serenysoft/rxdb-orion)

The Orion replication provides handlers for run replication with Orion REST API as the transportation layer.

## Installation

`npm i rxdb-orion`

## Usage

The package usage is simple, but there are some important rules to follow

### Frontend

- Array properties with ref will be replicated using [`sync` route](https://tailflow.github.io/laravel-orion-docs/v2.x/guide/relationships.html#syncing)
- For other relationship properties, a specific replication will be required for each one.

```typescript
import { replicateOrion } from 'rxdb-orion';
import { userSchema } from './schemas/user';
import { roleSchema } from './schemas/role';

const database = await createRxDatabase({
  name: 'mydb',
  storage: getRxStorageDexie(),
});

await database.addCollections({
  users: {
    schema: userSchema,
  },
  roles: {
    schema: roleSchema,
  },
});

const replicationState = replicateOrion({
  url: 'http://my.fake.api/users',
  params: { include: 'roles' },
  collection: users,
  batchSize: 3,
});

await replicationState.start();
```

#### Manager

It is common for an application to require handling multiple replications.
For this reason, the package includes the `Manager` class to assist in such situations.

As [Laravel Orion](https://tailflow.github.io/laravel-orion-docs) backend is unable to send events to the client,
the **manager** executes `reSync()` every `10000ms` by default.

You can customize the interval as you see fit.

```typescript
import { replicateOrion, Manager } from 'rxdb-orion';

const manager = new Manager([
  replicateOrion({
    url: 'http://my.fake.api/users',
    params: { include: 'roles' },
    collection: users,
    batchSize: 3,
  }),
  replicateOrion({
    url: 'http://my.fake.api/categories',
    collection: categories,
    batchSize: 3,
  }),
], 5000);

await manager.start();
```

To request an incremental pull for specific collections without changing the polling schedule, pass their names to `forceResync()`:

```typescript
await manager.awaitInitialSync();
manager.forceResync(['users']);
```

The method returns after requesting the pull. It ignores unknown names and skips replications that are still starting, paused, or canceled. If a selected replication is already pulling, RxDB can queue the request.

### Database

> **Important:**
> To ensure correct replication, define your `created_at`, `updated_at`, and `deleted_at` fields as `timestamp(6)` in your database migrations. This allows storage of milliseconds, which is required for accurate checkpointing and synchronization.

```php
use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

class CreateCategoriesTable extends Migration
{
  public function up()
  {
    Schema::create('categories', function (Blueprint $table) {
      $table->uuid('id')->primary();
      $table->string('name');
      $table->timestamps(6);
      $table->softDeletes(precision: 6);
    });
  }

  public function down()
  {
    Schema::dropIfExists('categories');
  }
}
```

> **Warning:**
> When a model has `hasMany` relations, replications run **in parallel**. Child records can be created before their parent record, so a foreign key constraint may be violated on the server.
>
> For this reason, do **not** create a foreign key constraint for `hasMany` relations in your migrations. Store the parent id as a plain column instead.
>
> When the server must observe the parent record only after its children, declare the children with `dependsOn`. The `Manager` starts the dependencies and awaits their initial replication before starting the dependent, and every dependent push waits for the dependencies to be in sync:
>
> ```typescript
> const childReplication = replicateOrion({
>   url: 'http://my.fake.api/lines',
>   collection: lines,
> });
>
> const parentReplication = replicateOrion({
>   url: 'http://my.fake.api/headers',
>   collection: headers,
>   dependsOn: [childReplication],
> });
>
> const manager = new Manager([
>   parentReplication,
>   childReplication
> ], 5000);
>
> await manager.start();
> ```
>
> Independent collections start and poll in parallel, even while a dependency is still syncing. The dependency check applies to every push, including initial sync, retries and periodic resyncs.
>
> Save child changes locally before saving the parent change that depends on them. This ordering is not a transaction across collections and cannot include child writes made after the dependency check. Include every dependency in the manager so it is polled and canceled with the rest.
>
> `start()` schedules initialization without waiting for synchronization; use `awaitInitialSync()` when needed. `stop()` only stops periodic polling; `cancel()` also cancels replication. Pending writes remain in local storage for the next replication, provided the database is preserved.

### Model

The package uses a [Scope](https://tailflow.github.io/laravel-orion-docs/v2.x/guide/search.html#filtering) to request all documents that have been written after the given checkpoint.

Therefore, it is recommended to create a trait for making the necessary model customizations.

```php
<?php

namespace App\Traits;

use Carbon\Carbon;
use Carbon\CarbonImmutable;
use DateTimeImmutable;
use DateTimeInterface;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Casts\Attribute;

trait Syncable {

    /**
     * Prepare a date for array / JSON serialization.
     *
     * @param  \DateTimeInterface  $date
     * @return string
     */
    protected function serializeDate(DateTimeInterface $date)
    {
        $instance = $date instanceof DateTimeImmutable
            ? CarbonImmutable::instance($date)
            : Carbon::instance($date);

        return $instance->toDateTimeString('millisecond');
    }

    /**
     * Determine if model is deleted
     */
    protected function _deleted(): Attribute
    {
        return Attribute::make(
            get: fn () => $this->deleted_at !== null,
        );
    }

    /**
     * Scope a query to models changed after the checkpoint, when provided.
     *
     * @param  \Illuminate\Database\Eloquent\Builder  $query
     * @param  string|null  $updatedAt
     * @param  string|null  $id
     * @return \Illuminate\Database\Eloquent\Builder
     */
    public function scopeMinUpdatedAt(
        Builder $query,
        ?string $updatedAt = null,
        ?string $id = null
    ): Builder {
        return $query
            ->when($updatedAt !== null, fn ($query) =>
                $query->whereRowValues(
                    ['updated_at', 'id'],
                    '>',
                    [$updatedAt, $id]
                )
            )
            ->orderBy('updated_at')
            ->orderBy('id');
    }
}

```

The first pull calls the scope without parameters; subsequent pulls provide both the timestamp and primary key. RxDB collections must use a simple primary key; composite primary keys are not supported. This example requires a database that supports row-value comparisons, such as MySQL, PostgreSQL, or SQLite. It assumes `updated_at` and the primary key are non-null and uses their ascending order for pagination.

```php
<?php

namespace App\Models;

use App\Traits\Syncable;
use Illuminate\Database\Eloquent\Model;

class User extends Model {

    use Syncable;

    ....
}
```

### Server-side attachments with Spatie Media Library

If you need attachments to sync across multiple devices, you must persist the file data on the server. The recommended approach is to use [Spatie Media Library](https://spatie.be/docs/laravel-medialibrary) with an **Orion controller hook**. The `_attachments` field flows directly in the request body — no push modifier needed.

#### 1. Configure the model

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Casts\Attribute;
use Spatie\MediaLibrary\HasMedia;
use Spatie\MediaLibrary\InteractsWithMedia;
use App\Traits\Syncable;

class User extends Model implements HasMedia
{
    use InteractsWithMedia;
    use Syncable;

    /**
     * Return base64-encoded attachments so RxDB can
     * store them locally on pull.
     */
    protected function _attachments(): Attribute
    {
        return Attribute::make(
            get: fn () => $this->getMedia('attachments')->mapWithKeys(function ($media) {
                return [$media->file_name => [
                    'type' => $media->mime_type,
                    'data' => base64_encode(stream_get_contents($media->stream())),
                ]];
            })->toArray(),
        );
    }
}
```

#### 2. Create a reusable controller trait

```php
<?php

namespace App\Http\Controllers\Api\Traits;

use Illuminate\Http\Request;
use Illuminate\Database\Eloquent\Model;

trait HandlesMedia
{
    /**
     * Process _attachments sent via push replication.
     * The _attachments field contains { name: { type, data } }
     * where data is base64-encoded.
     */
    protected function saveAttachments(Request $request, Model $model): void
    {
        $attachments = $request->input('_attachments', []);

        if (empty($attachments)) {
            return;
        }

        $model->getMedia()->each(fn($media) => $media->delete());

        foreach ($attachments as $name => $meta) {
            if (empty($meta['data'])) {
                continue;
            }

            $model->addMediaFromBase64($meta['data'])
                ->usingName($name)
                ->usingFileName($name)
                ->toMediaCollection();
        }
    }
}
```

#### 4. Use the trait in your Orion controllers

```php
<?php

namespace App\Http\Controllers\Api;

use Orion\Http\Controllers\Controller;
use App\Models\User;
use App\Http\Controllers\Api\Traits\HandlesMedia;

class UsersController extends Controller
{
    use HandlesMedia;

    protected $model = User::class;

    protected function afterSave(Request $request, User $user): void
    {
        $this->saveAttachments($request, $user);
    }
}
```

You can still add your own logic before or after calling `saveAttachments`




