# uak35/laravel-weighted-dbmanager

[![Latest Stable Version](https://poser.pugx.org/uak35/laravel-weighted-dbmanager/v)](https://packagist.org/packages/uak35/laravel-weighted-dbmanager) [![Total Downloads](https://poser.pugx.org/uak35/laravel-weighted-dbmanager/downloads)](https://packagist.org/packages/uak35/laravel-weighted-dbmanager) [![Latest Unstable Version](https://poser.pugx.org/uak35/laravel-weighted-dbmanager/v/unstable)](https://packagist.org/packages/uak35/laravel-weighted-dbmanager) [![License](https://poser.pugx.org/uak35/laravel-weighted-dbmanager/license)](https://packagist.org/packages/uak35/laravel-weighted-dbmanager) [![PHP Version Require](https://poser.pugx.org/uak35/laravel-weighted-dbmanager/require/php)](https://packagist.org/packages/uak35/laravel-weighted-dbmanager) [![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/UAK-35/laravel-weighted-dbmanager/badge)](https://scorecard.dev/viewer/?uri=github.com/UAK-35/laravel-weighted-dbmanager)

Smooth Weighted Round-Robin (SWRR) read-replica routing for Laravel 12.

Laravel picks a read replica with `Arr::random()`, which ignores how much
hardware each replica actually has. This package swaps that pick for a
`WeightedDatabaseManager` that:

- resolves an integer weight per replica from `cpu_cores` / `ram_gb` (linear or
  diminishing formula), or from an explicit `weight` key;
- runs one SWRR step per read connection — the same algorithm nginx uses for
  upstreams, so distribution is exact over Σweights draws and never clumps;
- keeps the SWRR state in Redis behind a Lua `EVAL`, so N PHP-FPM workers share
  one rotation instead of drifting apart;
- degrades to an in-process store when Redis is unavailable, and says so;
- tracks replica health with exponential cool-down (30 s → 30 min) and filters
  failing replicas out of the pool;
- can hand reads to the writer outside configurable `reader_windows`, and keep
  `pgcat.toml` in lock-step with that decision.

## How the wiring works

Laravel chooses the read host in
`Illuminate\Database\Connectors\ConnectionFactory::getReadConfig()` — **not** in
`DatabaseManager`. So the provider does two things:

1. binds `db.factory` to `WeightedConnectionFactory`, and
2. installs a resolver on it that calls
   `WeightedDatabaseManager::readConfigFor()` for every read PDO.

`readConfigFor()` then decides, in order: the writer (when a `TimeWindowResolver`
says we are outside every reader window) → Laravel's own random pick (when the
replicas carry no `cpu_cores` / `ram_gb` / `weight` metadata, so upgrading is a
no-op) → SWRR over the weighted, health-filtered pool.

Binding the factory is what makes any of this run; the manager alone cannot
intercept the choice.

## Requirements

- PHP 8.4+ — the floor `composer.json` enforces with `"php": "^8.4"`
- Laravel 12 (`illuminate/console`, `illuminate/database`, `illuminate/http`,
  `illuminate/redis`, `illuminate/routing`, `illuminate/support`)
- Redis (`ext-redis` or `predis/predis`) if `swrr.primary_store` is `redis` — the
  default. `local` works without Redis but only coordinates within a single
  process.
- A host app whose replica entries carry `cpu_cores`, `ram_gb` or `weight`.
- pgcat — optional, and PostgreSQL-only: the flipper never acts on a MySQL,
  MariaDB, SQLite or SQL Server connection (see [Pgcat](#pgcat)).

## Installation

```bash
composer require uak35/laravel-weighted-dbmanager
```

Two steps follow, and neither is optional:

1. **Publish the config, then edit it.** The application owns this file:

   ```bash
   php artisan vendor:publish --tag=db-manager-config
   ```

   See [The application owns its config](#the-application-owns-its-config) for what
   that means in practice.
2. **Register the provider.** It replaces the framework's `DatabaseServiceProvider`
   and is not auto-discovered — see
   [Register the provider](#register-the-provider-explicit--it-is-not-auto-discovered).

### The application owns its config

Every install keeps its own `config/db-manager.php`, and that copy is the
configuration the application runs on. The file shipped inside the package is the **sample** it is published from.

The sample holds sample values — values that illustrate the shape of the config,
not values chosen for your installation. Publishing it is therefore the start of the
config step rather than the end of it: the installer is expected to open the
published copy and change it. That is the intended workflow, not a workaround.

If the published copy is missing the package still merges its sample as the base,
so nothing breaks — but the app is then running on sample values, which is an
unfinished installation rather than a configured one.

### Publishing on Composer's install and update events

Publishing is a Composer step, but Composer will not take it on the package's
behalf: **only the root package's scripts run**, so the scripts declared in this
package fire when this checkout is the root and never when an application requires
it as a dependency. The application declares the call itself, beside its other
publish scripts:

```json
"post-install-cmd": [
    "@php artisan vendor:publish --tag=db-manager-config --ansi"
],
"post-update-cmd": [
    "@php artisan vendor:publish --tag=db-manager-config --ansi"
]
```

Note the missing `--force`: `vendor:publish` copies a file only when the
destination does not exist and reports `SKIPPED` when it does. That is precisely
the behaviour this setup wants — every install ends with a config the application
owns, and no install ever writes over the copy the installer has edited.

An unknown tag is not an error either: the framework prints
`No publishable resources for tag [...]` and exits `0`, so the line is harmless in
an application that has the package installed but not yet wired up. Deploys that
run `composer install --no-scripts` skip it; run the artisan command from the
release step instead.

A checkout of this package carries the same call as a script of its own, which you
can point at an application by hand:

```bash
composer publish-config                   # from a checkout of this package
php bin/publish-config.php path/to/app     # or at an application, from a checkout
```

That script is one of the developer tools under `bin/`, and a distributed copy of
this package holds all of them back: `bin/` is `export-ignore`d whole, so an
application receives none of them. The artisan call above is an application's way;
these two lines are a checkout's.

Which is also why this package declares no install event of its own that runs it.
A `post-install-cmd` fires in a checkout and in a copy taken out of the tarball
alike, and this script is in the first and not in the second — so the line could
only ever have done nothing in a checkout, where there is no application to publish
into, and failed the install of a distributed copy. `composer publish-config` is
how a checkout asks for it; an application's own `post-install-cmd` is how the
application does.

Given a directory that is not an application, it says so and exits `0`, so a stray
call is never an error. Given an application it runs `vendor:publish` for the tag,
and fails with a hint when the tag does not resolve — which is what happens while
the provider is still unregistered, since the tag comes from the provider's
`boot()`.

### Linking into a local application (read the package from disk)

To point an application at a working copy of this package instead of a tagged
release, register the checkout as a Composer path repository and require it at
its dev version. `bin\composer-link.cmd` does both, from the application root:

```bat
rem run this from the root of the Laravel application, not from the package
bin\composer-link.cmd path\to\laravel-weighted-dbmanager
```

It reads `name` out of the package's `composer.json`, writes a
`repositories.local` path entry into the application's `composer.json`, and
requires `<name>:@dev`. Composer then **junctions**
`vendor\uak35\laravel-weighted-dbmanager` onto the checkout, so an edit under
`src/` is live in the application with no commit and no `composer update`.

Anything after the directory is forwarded to `composer require`, so flags pass
straight through:

```bat
bin\composer-link.cmd path\to\laravel-weighted-dbmanager --dry-run
```

`--help` prints the full description. `COMPOSER_LINK_COMPOSER`,
`COMPOSER_LINK_PHP` and `COMPOSER_LINK_JQ` override the programs it detects.
PHP reads the JSON, so unlike the bash original this needs no `jq`.

Undo with `composer remove uak35/laravel-weighted-dbmanager` and
`composer config --unlink repositories.local`.

### Register the provider (explicit — it is not auto-discovered)

The package provider extends `Illuminate\Database\DatabaseServiceProvider` and
must **replace** it: two providers binding `db` means whichever registers last
wins. That is why `extra.laravel.providers` is intentionally empty —
auto-discovery can only *add* the provider, never remove the framework's.

`Illuminate\Foundation\Bootstrap\RegisterProviders` builds the provider list
like this:

```php
config('app.providers') ?? ServiceProvider::defaultProviders()->toArray()
// … and only then appends whatever bootstrap/providers.php returns
```

So `bootstrap/providers.php` can only append. The framework's
`DatabaseServiceProvider` is one of the 23 entries in `defaultProviders()` and
cannot be dropped from that file. Declare the swap in `config/app.php` instead,
built from the defaults so no other framework provider is lost:

```php
'providers' => \Illuminate\Support\ServiceProvider::defaultProviders()->replace([
    \Illuminate\Database\DatabaseServiceProvider::class
        => \Uak35\WeightedDbManager\Providers\WeightedDatabaseServiceProvider::class,
])->toArray(),
```

`replace()` swaps the class in place and leaves the other 22 defaults alone. It
is keyed by class name, so the key is simply ignored if the framework ever stops
listing `DatabaseServiceProvider` by default.

The package ships that file as a starting point: `config/app.php` is the Laravel
12 skeleton with exactly this block appended. It points the map at
`App\Providers\WeightedDatabaseServiceProvider` — an app-local provider that
extends the package one — so point the map at
`Uak35\WeightedDbManager\Providers\WeightedDatabaseServiceProvider` itself if you
have no app-local subclass.

Two things worth knowing:

- Registering the package provider in `bootstrap/providers.php` "works" only by
  accident of ordering: the framework's provider registers first, so the package
  provider overwrites the `db` binding — leaving two providers claiming `db`. The
  `providers` key removes the ambiguity instead of relying on it.
- With a cached config (`php artisan config:cache`) `RegisterProviders` skips the
  merge step entirely and reads `app.providers` from
  `bootstrap/cache/config.php`. The swap still applies; re-run `config:cache`
  after editing the key.

## Configuration

The application owns `config/db-manager.php`. Every install keeps its own copy and
edits that; the package's copy is the sample it is published from.

| File                                                            | Role                                                                                |
|-----------------------------------------------------------------|-------------------------------------------------------------------------------------|
| `<app>/config/db-manager.php`                                   | the configuration — installed once, edited per app                                  |
| `vendor/uak35/laravel-weighted-dbmanager/config/db-manager.php` | the sample `vendor:publish` copies, and the fallback when the app's copy is missing |

The two are combined by Laravel's `mergeConfigFrom()`, which merges shallowly with
the app's copy winning. Because the whole config is a single nested `swrr` block,
an app copy **shadows** the sample completely rather than key by key: what your
`config/db-manager.php` contains is what the app runs on.

The `swrr` block is global; per-connection tunables stay on the connection itself,
next to the `read` list being weighted.

| Key                              | Env                            | Sample value                 | Meaning                                                                               |
|----------------------------------|--------------------------------|------------------------------|---------------------------------------------------------------------------------------|
| `swrr.connection`                | `SWRR_CONNECTION`              | *(unset)*                    | The connection the pgcat gate, the flipper and `db:doctor` follow; unset ⇒ `database.default`. Set it when the app's real PostgreSQL path is a **non-default** connection — e.g. the one `app.default_api_connection` (`API_DB_CONNECTION`) names while `database.default` stays on SQLite. `db:doctor --json` publishes the value as `swrr_connection` beside the `default_connection` it followed, because unset and set-to-the-default are the same routing and two different settings to change |
| `swrr.primary_store`             | `DB_STORE_PRIMARY`             | `redis`                      | `redis` or `local`                                                                    |
| `swrr.redis_connection`          | `SWRR_REDIS_CONNECTION`        | `default`                    | Connection name used by `RedisAtomicStateStore`                                       |
| `swrr.state_ttl`                 | `SWRR_STATE_TTL`               | `86400`                      | TTL (s) for the SWRR state key                                                        |
| `swrr.key_prefix`                | `SWRR_KEY_PREFIX`              | `swrr`                       | Key prefix, shared by both stores                                                     |
| `swrr.allow_local_fallback`      | `SWRR_ALLOW_LOCAL_FALLBACK`    | `true`                       | Fall back to the in-process store instead of throwing. Read as a **switch** — on/off, `1`/`0`, `'on'`/`'off'`, `'yes'`/`'no'` — and a value that is none of those is refused rather than cast |
| `swrr.default_weight_cpu_factor` | `DB_DEFAULT_WEIGHT_CPU_FACTOR` | `3.0`                        | CPU multiplier when a connection sets none                                            |
| `swrr.default_weight_ram_factor` | `DB_DEFAULT_WEIGHT_RAM_FACTOR` | `3.375`                      | RAM multiplier when a connection sets none                                            |
| `swrr.default_weight_formula`    | `DB_WEIGHT_FORMULA`            | `linear`                     | `linear` or `diminishing`                                                             |
| `swrr.reader_windows`            | —                              | `10:00–14:20`, `17:00–20:30` | List of `['start' => 'HH:MM[:SS]', 'end' => 'HH:MM[:SS]']` where readers **are** used — an entry that is not that shape is refused, never read as a window |
| `swrr.reader_days`               | —                              | `[1,2,3,4,5]`                | ISO-8601 days readers are allowed on; one day number, or an array of them (`'1,2,3'` as a single string is refused) |
| `swrr.timezone`                  | —                              | `UTC`                        | Timezone for window evaluation                                                        |
| `swrr.read_path.enabled`         | `SWRR_READ_PATH_ENABLED`       | `false`                      | Whether `db:doctor` asks each endpoint of the connection's `read` list — and the writer — what it is capped at and whether a standby keeps `hot_standby_feedback` on: the `read caps` and `standby feedback` rows, in [docs/read-path-cancellations.md](docs/read-path-cancellations.md). Read as a **switch**; a value that is not one is refused, with the spellings, and resolves to the documented default — off — so a typo cannot arm a connection per endpoint. On, those two rows are one connection per endpoint, one query each, on a throwaway connection that is purged whatever the query did; off, they say the probe is not armed rather than reporting silence as if the endpoints had been asked. Neither row fails an endpoint that did not answer, and `--connection-only` leaves both out. The third read-path row (`read/write pair`) asks nothing and is answered whatever this says |
| `swrr.read_path.timeout_ms`      | `SWRR_READ_PATH_TIMEOUT_MS`    | `2000`                       | How long one endpoint's reading may take to connect before it is reported as one that did not answer, in milliseconds — rounded up to whole seconds, because that is the unit the driver takes. It bounds the *connect* and not the statement, so an endpoint that is not there costs this bound rather than the driver's own default, which is what keeps a preflight from being made to wait on it |
| `swrr.pgcat`                     | `SWRR_PGCAT_*`                 | *(see [Pgcat](#pgcat))*      | Pgcat flipper settings — **PostgreSQL connections only**                              |
| `swrr.health.pinned_query`       | `SWRR_HEALTH_PINNED_QUERY`     | `true`                       | Whether `GET /health/db` runs one real query — `select 1` — on the connection the package follows before it is allowed to answer `ok` (see [Health endpoint](#health-endpoint)). Read as a **switch**; a value that is not one resolves to the documented default — on — and is reported as `pinned.refused`. Turn it off only where no database exists behind that connection at all — a test fixture, a configuration inspection — because with it off the endpoint's status is the state store's again, and `pinned.checked` is `false`. It is the *endpoint's* switch and reaches nothing else: `db:doctor --real-test` asks the same statement on purpose, and a run a gate passes that flag to is asking its own question |
| `swrr.health.host_interface`     | `SWRR_HEALTH_HOST_INTERFACE`   | `eth1`                       | The interface `pinned.host_ip` reports: the IPv4 address of this container on that interface, read with PHP's `net_get_interfaces()` while the response is built. `eth1` is the documented default — the name the field carried before the key existed — and Docker's default bridge (`eth0`) is the ordinary reason to change it. A value that is empty, whitespace or not a string resolves to `eth1`; a name this host does not have publishes `null`, exactly as an absent interface does. The address never moves `status`, and the decision is in [docs/health-host-ip.md](docs/health-host-ip.md) |

The sample sets two weekday windows — `10:00–14:20` and `17:00–20:30`, read
in `swrr.timezone` (UTC) — so reads are served by the weighted replica pool
inside them and by the writer for the rest of the day. Leave `reader_windows`
empty or unset and `TimeWindowResolver` is permissive instead: reads always go to
the replica pool. Either way reads are served by the writer on non-reader days
and outside every window (start inclusive, end exclusive), and a window like
`['start' => '00:00:00', 'end' => '00:00:00']` can never match, which is a
convenient way to force writer-only mode.

A window written any other way is **refused**, not repaired. An entry that is not an
array — the flat `'10:00-14:20'` is the first one everybody writes — is left out of the
windows the resolver is built with, logged at `error` level by every boot that sees it,
and failed by `db:doctor`'s `reader windows` row, so `--strict` rejects it in a
pipeline. Reading it silently as *no window at all* is what used to happen, and it is
the worst of the options: it inverts the setting, so reads use the replica pool at every
hour while the config says the writer covers the margins. Well-formed entries beside a
refused one still apply, and the message says how many, so a typo costs the entry rather
than the fallback. Nothing throws, so an installation with a typo boots and serves — it
just stops doing so quietly. The decision and the alternatives are recorded in
[docs/reader-windows-refusal.md](docs/reader-windows-refusal.md).

`swrr.reader_days` is refused the same way, for the same reason. A day list is a list of
day numbers — `[1, 2, 3, 4, 5]`, or the single `'3'` a scalar `.env` value produces — and
`'1,2,3'`, which is how a list is written in `.env`, is not one. It used to be dropped
entry by entry, leaving no day at all, and no day leaves the resolver permissive: a day
list meant to restrict reads runs as its opposite, all week. It is logged at `error`
level by every boot that sees it under `swrr.reader_days.refused`, and `db:doctor`'s
`reader windows` row `FAIL`s on it, naming the value and quoting the accepted shape. A
list with one bad entry keeps the entries that are days, and says how many.

A boot reports **every** reader finding it can, not the first one it finds: a flat window
string beside a comma-separated day list is two log lines and two records, each closed out
by the boot that sees its own fix. One key is one finding, though — the record keeps one
entry per key — so the two ways the pool ends up unused (no day in 1…7, no window that can
ever be entered) are one sentence when both hold. That rule is enforced rather than assumed:
`BootAudit` logs *every* finding a boot produced before it remembers any of them, and two
findings claiming one key are logged for what they are — a defect in the package — with the
louder of the two kept for the record, so a branch that reuses a key cannot cost another
finding its log line. Nothing is claimed about windows when the day list leaves the resolver
permissive: mode is decided before a window is read, so those reads cannot be wrong about
one. The rule and the alternatives are in
[docs/boot-audit-finding-keys.md](docs/boot-audit-finding-keys.md).

Switches are read, not cast. `swrr.allow_local_fallback`, `swrr.pgcat.enabled` and
`swrr.pgcat.use_reload` are on/off settings, and PHP's own rule for turning a value into
a boolean makes `'false'`, `'off'` and `'no'` — the three ways everyone writes *off* —
into `true`. On `swrr.pgcat.enabled` that is not a cosmetic slip: it arms a file swap the
operator asked for the opposite of. So each is read from a closed list of spellings —
`true`/`false`, `1`/`0`, `'on'`/`'off'`, `'yes'`/`'no'`, case and surrounding space ignored
— and anything else is **refused**: the setting resolves to the value its own documentation
prints (the flipper stays off, a flip reloads, local fallback stays on), the boot logs it at
`error` level under its own key (`swrr.pgcat.enabled.refused`, `swrr.pgcat.use_reload.refused`,
`swrr.allow_local_fallback.refused`), and `db:doctor`'s `switch values` row fails on it.
That is also why the sample config does **not** wrap those values in `(bool) env(...)`: the
cast upstream would swallow the typo before the package could refuse it. The decision and the
alternatives are recorded in [docs/switch-values.md](docs/switch-values.md).

Each key can also come from `.env`: the sample resolves them through `env()`, and a
published copy carries those calls across, so `.env` stays the place for
per-environment values while the file stays the place for everything else.

### Upgrading

Shallow merging cuts both ways. A key added to the sample by a newer version does
not reach an app whose copy predates it, because that copy's `swrr` block replaces
the sample's wholesale. After a `composer update`, compare the two and carry any new
keys across:

```bash
# Unix
diff -u config/db-manager.php vendor/uak35/laravel-weighted-dbmanager/config/db-manager.php

# Windows
fc config\db-manager.php vendor\uak35\laravel-weighted-dbmanager\config\db-manager.php
```

Never reach for `vendor:publish --force` on a config you have edited: it overwrites
your copy with the sample.

### Weighting a connection

```php
'pgsql' => [
    'driver' => 'pgsql',
    'write' => [[ 'host' => '127.0.0.1', 'port' => 5433, /* … */ ]],
    'read' => [
        ['host' => '10.0.1.11', 'port' => 5432, 'cpu_cores' => 16, 'ram_gb' => 64],
        ['host' => '10.0.1.12', 'port' => 5432, 'cpu_cores' => 8,  'ram_gb' => 32],
        ['host' => '10.0.1.13', 'port' => 5432, 'weight' => 0],   // explicitly disabled
    ],
    // optional per-connection overrides
    'weight_formula' => 'diminishing',
    'weight_cpu_factor' => 3.0,
    'weight_ram_factor' => 3.375,
],
```

`linear` → `round(cores × cpu_factor + ram_gb × ram_factor)`.
`diminishing` → `round(cores^0.7 × cpu_factor + √ram_gb × ram_factor)`, for clusters
spanning very different hardware tiers.

## Pgcat

[pgcat](https://github.com/postgresml/pgcat) is a PostgreSQL connection pooler. It
sits between the app and the database and decides which server a query reaches, so
when `reader_windows` moves reads between the replica pool and the writer, pgcat has
to be told as well. `PgcatConfigFlipper` does that — it copies the variant of
`pgcat.toml` matching the current mode into place, signals pgcat, and records the
mode it applied. `db:pgcat-flip` drives it.

What a deployment has to provide for any of that to work — the three rendered variants and the
prune that runs before pgcat starts, a pinned and compiled pooler, the boot stamp, the per-minute
entry with its window and its lock, a writable state directory, a spawnable supervisor, the
container health check that asks the pooler rather than a cached route, and the two deploy gates that
read this package — is one record, [docs/deployment-contract.md](docs/deployment-contract.md), with
the row or command that asks about each requirement.

### It only ever acts on a PostgreSQL connection

pgcat proxies PostgreSQL and nothing else. The provider therefore tells the flipper
which connection is current (`database.default`) and which driver it uses, and the
flipper refuses to act on a driver it cannot front — MySQL, MariaDB, SQLite, SQL
Server. There is no pool to swap and no `pgcat.toml` to keep in step, so on those
connections:

| Surface                                                        | Behaviour                                                                                                                                                                                                                                                                              |
|----------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `status()['enabled']`                                          | `false`                                                                                                                                                                                                                                                                                |
| `status()['configured_enabled']`                               | what `swrr.pgcat.enabled` alone says, so an explicit setting is not hidden                                                                                                                                                                                                             |
| `status()['connection']`, `['driver']`, `['driver_supported']` | name the connection and why it is off                                                                                                                                                                                                                                                  |
| `status()`                                                     | the full snapshot: everything below plus the file paths and commands                                                                                                                                                                                                                   |
| `disabledReason()`                                             | the sentence explaining it — `null` whenever pgcat does apply                                                                                                                                                                                                                          |
| `armedReason()`                                                | the opposite sentence — names both conditions that passed, the switch and the driver; `null` whenever pgcat does *not* apply                                                                                                                                                           |
| `isMismatched()` / `armingWarning()`                           | the states that read as armed but cannot act: `swrr.pgcat.enabled = true` on a connection pgcat cannot front (`mismatch` is `true`), or an armed flipper missing one of its three paths (a flip would throw). The flipper stays inert either way, and the warning names what to change |
| `db:pgcat-flip`, `--watch`, `--force-mode`                     | the command prints that reason and exits `0` at once; it never enters the watch loop, so a scheduled or supervised run costs nothing                                                                                                                                                   |
| `applyCurrentState()` / `forceMode()`                          | a *no change* result carrying the same reason, returned before the lock, the file copy or supervisorctl                                                                                                                                                                                |
| `db:pgcat-flip --status`                                       | prints all of it, including the inactive reason, the armed reason and any warning; `--pool-probe` adds the one live reading — the running pooler's own answer — to that report and nothing to the default one |
| `db:replica-status`                                            | the same snapshot as a `Pgcat:` line — active with driver, connection and mode, or inactive and why — plus a `Warning:` line when it is expected to act but cannot                                                                                                                     |
| `GET /health/db`                                               | the same snapshot in a `pgcat` block (see [Health endpoint](#health-endpoint))                                                                                                                                                                                                         |
| the application log                                            | two `[WeightedDB]` lines, at boot: a warning per process while the setting and the driver disagree, and a warning on the boot that sees it corrected — the first state would otherwise never be mentioned, the second would never be closed out                                                                |

PostgreSQL is recognised as `pgsql`, `postgres` or `postgresql`, matched
case-insensitively. A flipper constructed without a driver — which is what the unit
tests do — keeps its unrestricted behaviour.

Being inert is not the same as being wired correctly, so the two are reported
separately: `reason` says why it will not act, `armed_reason` says why it will, and
exactly one of them is `null`. When the setting and the driver disagree —
`swrr.pgcat.enabled = true` on a connection pgcat cannot front — `mismatch` is
`true` and `armingWarning()` carries the sentence, because the flipper will never
flip however long it runs.

That case is also **logged**, once per process at boot, so it is visible without
anyone reading `/health/db`:

```
[WeightedDB] swrr.pgcat.enabled is true but pgcat will never act: connection "sqlite"
uses driver "sqlite", and pgcat only fronts PostgreSQL. Set swrr.pgcat.enabled = false,
or point database.default at the pgcat-fronted connection. {"connection":"sqlite","driver":"sqlite"}
```

"Once per process" is the point: Octane reuses a worker, so it is one line per
worker rather than one per request or per flip. The guard is static, so a process
that boots several applications — the test suite, `config:cache` — still logs it
once. An armed flipper whose paths are not mounted yet is transient and is not
logged; a flip reports that as a failure on its own.

**The other half of the story.** Correcting the mismatch means editing
configuration, and configuration is read once per process — so the boot that sees
the fix is a different process from the one that logged the warning, and a static
guard cannot tell it that there is anything to resolve. The unresolved mismatch is
therefore written down, beside the flipper's own state file:

```
$TMPDIR/pgcat-flip-state.json        the flipper's last applied mode
$TMPDIR/pgcat-flip-state-gate.json   the mismatch that has not been resolved yet
```

```json
{
    "gate_state": "mismatch",
    "connection": "sqlite",
    "driver": "sqlite",
    "reported_at": "2026-09-25T12:25:15+00:00"
}
```

The record lives in `dirname(swrr.pgcat.state_file)`, so it follows whatever
persistence that path was given — a `/var/lib/…` state file survives a reboot, the
`sys_get_temp_dir()` default does not. It exists only while a mismatch is
unresolved: the boot that finds the gate open while it stands logs the resolution
and deletes it, and an installation that was never mismatched never creates it. The
two lines then sit next to each other in the log:

```
[WeightedDB] swrr.pgcat.enabled is true but pgcat will never act: connection "sqlite" uses driver "sqlite", and pgcat only fronts PostgreSQL. … {"severity":"warning","connection":"sqlite","driver":"sqlite"}
[WeightedDB] Pgcat flipping is active, so the earlier mismatch no longer applies. {"severity":"warning","resolved":true,"connection":"pgsql","driver":"pgsql","mismatch_reported_at":"2026-09-25T12:25:15+00:00"}
```

The resolution is a `warning` for the same reason the store's recovery is: window
flips start happening from that boot on, which is worth noticing. It is logged once
per transition rather than once per boot, the record is cleared so that a second
mismatch is reported as a new problem instead of being resolved by the boot after
it, and switching pgcat off on purpose resolves nothing — the record stays, so a
later, correct arming still closes the warning out. Both writes are silenced and
never fatal: a read-only deploy loses the pair of lines, not the application, and
`db:doctor`'s `pgcat files` row reports that directory as unwritable so the loss is
visible where someone can act on it.

### Flipper settings

The `pgcat` block lives inside `swrr`, and every key is optional. The sample ships
it switched **off** — flipping is a deliberate step, so turn it on in your own copy
once the paths below point at your pgcat install:

```php
'pgcat' => [
    // No (bool) here on purpose: a cast reads 'off' as on, so `enabled` and
    // `allow_local_fallback` hand over the value as written and let the package
    // read it — see "Switches are read, not cast" above.
    'enabled'          => env('SWRR_PGCAT_ENABLED', false),
    'config_path'      => env('SWRR_PGCAT_CONFIG', '/etc/pgcat/pgcat.toml'),
    'readers_path'     => env('SWRR_PGCAT_READERS', '/etc/pgcat/pgcat-readers.toml'),
    'no_readers_path'  => env('SWRR_PGCAT_NO_READERS', '/etc/pgcat/pgcat-no-readers.toml'),
    'restart_command'  => 'supervisorctl restart "pgcat:*"',
    'reload_command'   => 'supervisorctl signal HUP "pgcat:*"',
    'use_reload'       => true,
    'state_file'       => sys_get_temp_dir().'/pgcat-flip-state.json',
    'lock_file'        => sys_get_temp_dir().'/pgcat-flip.lock',
],
```

| Key                     | Env                     | Sample value                     | Meaning                                                                                  |
|-------------------------|-------------------------|----------------------------------|------------------------------------------------------------------------------------------|
| `pgcat.enabled`         | `SWRR_PGCAT_ENABLED`    | `false`                          | Master switch, still subject to the PostgreSQL-only rule above. The sample leaves it off |
| `pgcat.config_path`     | `SWRR_PGCAT_CONFIG`     | `/etc/pgcat/pgcat.toml`          | The file pgcat reads                                                                     |
| `pgcat.readers_path`    | `SWRR_PGCAT_READERS`    | —                                | Variant applied while readers are in use                                                 |
| `pgcat.no_readers_path` | `SWRR_PGCAT_NO_READERS` | —                                | Variant applied in writer-only mode                                                      |
| `pgcat.restart_command` | —                       | `supervisorctl restart "pgcat:*"`    | Run after the swap — the program name has to match what supervisord runs              |
| `pgcat.reload_command`  | —                       | `supervisorctl signal HUP "pgcat:*"` | Used instead when `use_reload` is true                                                |
| `pgcat.use_reload`      | —                       | `true`                           | Prefer a HUP over a full restart. Read as a **switch** like `allow_local_fallback`, so `'no'` is off and a value that is neither is refused |
| `pgcat.state_file`      | —                       | `sys_get_temp_dir()`             | Last applied mode, so a poll that changes nothing copies nothing — the boot check keeps its unresolved-mismatch record beside it |
| `pgcat.lock_file`       | —                       | `sys_get_temp_dir()`             | Mutex — a concurrent flipper returns *skipped*                                           |

The swap is atomic: the variant is written to `{config_path}.tmp.{pid}` and then
`rename()`d, so pgcat never reads a half-written file; only then is the restart or
reload signal sent. Either transition is one copy plus one signal.

A flip also **judges its supervisor command before it replaces anything**, and **puts the
previous file back if the command fails anyway**. Both exist for the same state, which is
the one an operator cannot see: a new `pgcat.toml` on disk while the running pgcat
processes still hold the old one. Nothing is wrong *yet* — and then pgcat restarts for some
unrelated reason, and comes up in a mode no window asked for.

| When the command cannot work | What a flip does                                                                                          |
|------------------------------|-----------------------------------------------------------------------------------------------------------|
| before the swap              | refuses: nothing is copied, nothing is run, no mode is recorded — so the next poll retries and the flip goes through by itself once the command is fixed |
| after the swap (it passed the check and failed anyway) | rolls the previous variant back, so disk and running processes agree again        |

The check is the same read-only question `db:doctor` asks — `supervisorctl status
"pgcat:*"`, never a restart or a signal — so the row and the flip cannot disagree about
whether a command works. It costs one process per flip attempt, and only when a flip is
actually about to happen. A rollback that itself fails says so, loudly, in the flip's
error: that is the one outcome that needs a human.

That last step is a *shell* command line, so two things about the name in it matter.
It has to match what supervisord runs — `"pgcat:*"` addresses every program in a group
called `pgcat` (which is what a `[program:pgcat]` section becomes), and a single
program can be named on its own — and it has to be quoted, because an unquoted
`pgcat:*` is a glob: the shell may rewrite it before supervisorctl ever sees it, and
what arrives is then decided by the working directory at the moment of the flip.
`php artisan db:doctor`'s `pgcat supervisor` row judges both of those, plus whether
supervisorctl resolves for the user the flipper runs as and whether supervisord knows
that name — see [Preflight](#preflight-dbdoctor).

### Rehearsing a flip: `--dry-run`

A window flip is a file replaced and a process restarted, and the person who wants to
know whether that will work is rarely the person who is allowed to do it. `--dry-run`
performs every step of a flip that leaves nothing behind and reports the two that do:

```
$ php artisan db:pgcat-flip --dry-run
[dry run] would flip: never → readers (nothing was renamed, and pgcat was neither signalled nor restarted)
  lock             done     taken and released: /var/lib/lpr/pgcat-flip.lock
  read source      done     /etc/pgcat/pgcat-readers.toml (1892 bytes)
  supervisor check done     supervisorctl resolves to /usr/bin/supervisorctl and knows "pgcat:*": pgcat:pgcat_00 RUNNING pid 4242, uptime 0:12:34
  write temp       done     /etc/pgcat/pgcat.toml.tmp.4711 (1892 bytes)
  remove temp      done     the rehearsal leaves nothing behind
  rename           would    /etc/pgcat/pgcat.toml.tmp.4711 → /etc/pgcat/pgcat.toml (the content would change)
  supervisor       would    supervisorctl signal HUP "pgcat:*"
  state file       would    /var/lib/lpr/pgcat-flip-state.json (writable, left as it is)
```

The source is read for real, the flip's own supervisor check is run for real (it is
read-only — the same `supervisorctl status "pgcat:*"` the flip makes before it replaces
anything), and the temp file the swap writes is written for real into the target's own
directory — then removed again. That write is the one thing a metadata check cannot do:
`db:doctor`'s `pgcat files` row judges the directory with `is_writable` and deliberately
leaves no trace, and a directory can pass that and still refuse the write. Proving the
write also proves the rename's precondition, since the two are on the same filesystem;
the rename itself is reportable and cannot be rehearsed without doing it.

Three things it does not do, and says so:

| Not taken                       | Why                                                                                                                   |
|---------------------------------|-----------------------------------------------------------------------------------------------------------------------|
| the rename                      | the point of a rehearsal                                                                                              |
| the supervisor command          | nothing is restarted, signalled or stopped — the command a flip would run is printed instead                          |
| the state write                 | recording a mode that was never applied would make the next real flip believe it had already happened                |

The state file's *writability* is still answered, from metadata, because a flip's write to
it is silenced: an unwritable one produces a flip that reports success and then repeats
on every poll, restarting pgcat each time. The rehearsal calls that a **failure** even
though the flip would technically succeed — that is the outcome worth catching before the
window.

Exit codes are the question, not the outcome: `0` when a flip would happen *or* when
there is nothing to do (mode unchanged, flipper not armed, lock held — a flip would skip
those too), and `1` only when a step a flip needs did not work. That makes it usable as a
preflight on a deploy that is not allowed to flip anything yet:

```bash
php artisan db:pgcat-flip --dry-run || exit 1   # would the next flip work?
```

`--dry-run --force-mode=writer` rehearses the forced flip exactly as `--force-mode`
applies it, `--status` wins when both are passed (a state report is what was asked for),
and `--dry-run --watch` is refused rather than half-honoured: a watch daemon whose every
pass is a rehearsal looks exactly like one that is flipping.

`--status` is an offline report — it reads configuration, the state file and pgcat's own
file, and opens no socket — so it stays usable on a host that is the wrong side of the
pooler. `--status --pool-probe` asks for the one reading that leaves the process: the
running pooler's own answer about the pools the variant declares, the same verdict
`db:doctor`'s `pool probe answer` row and `/health/db`'s `pool_probe` block carry. It needs
`--status` — a run printing no report has nowhere to put the answer — and it changes the
report, not the exit code: an installation that wants a code for a pooler missing a pool
has the doctor's row. The flag is not a switch and is not remembered: the next `--status`
is offline again, which is what keeps a diagnostic safe to run where the pooler cannot be
reached.

`--json` reports any of it as one object instead of the rendered report — the verdict, the
exit code and the evidence, for a pipeline to assert on rather than to grep: see
[the JSON report](#the-json-report-one-object-for-a-pipeline).

The flip itself follows the same mapping, which is written out as a table of its own
under [Flipping](#flipping-dbpgcat-flip) below: applied, nothing to do and skipped all
exit `0`, and only a step that did not work — or a source config that is not there — exits
`1`. A refused flag combination exits `1` without reaching the flipper at all.

One trace is left on purpose: the lock file, because a flip takes that lock too and
cannot take it if the directory will not accept it. It is the same file every flip
leaves behind.

Which steps can be rehearsed and which cannot, what each failure means and why a rehearsal
is a command rather than a `db:doctor` row is written up in
[docs/pgcat-flip-dry-run.md](docs/pgcat-flip-dry-run.md).

## Degradation, and why it is not silent

When the primary store is unhealthy, the manager serves from an in-process
`LocalStateStore` and logs an `error` **once** per process:

```
[WeightedDB] Degraded to the in-process SWRR store. Read rotation is no longer
shared across PHP workers until the primary store recovers.
```

When the primary store answers again it logs a `warning` and releases the
fallback. `healthSummary()` — and therefore `/health/db` and
`db:replica-status` — reports which store is actually serving:

| field           | meaning                                         |
|-----------------|-------------------------------------------------|
| `store`         | the store serving requests right now            |
| `store_healthy` | health of the **primary** store                 |
| `primary_store` | the configured primary store (`redis(default)`) |
| `degraded`      | `true` once this process has fallen back        |

A worker serving from the in-process store is *not* sharing a rotation with its
siblings, so it is worth alerting on. Set
`swrr.allow_local_fallback = false` to hard-fail instead of degrading:

```php
$manager->setAllowLocalFallback(false);
```

### A store that is not there yet is not a failing store

Connection configs are built while providers register — any application that touches
the schema in `register()` does exactly that — so the first replica choice of a
process can happen before the application has bound `redis`. That pick falls back
like any other failure, but it is deliberately not counted as one: three early picks
would otherwise mark the store unhealthy, and that worker would stop using Redis for
the rest of its life. One `warning` records it per process:

```
[WeightedDB] This pick fell back to the in-process store.
{"store":"redis(default)","connection":"pgsql","reason":"The redis(default) store
 cannot be used: the container has no \"redis\" binding yet."}
```

The timing of that probe — how often an installation may PING its store, and why a
`static` guard cannot bound it — is recorded in
[docs/boot-audit-store-probe.md](docs/boot-audit-store-probe.md), together with the
mechanisms that were rejected and the measurements behind the choice.

The store reaches Redis through the container rather than the `Redis` facade, and
that is not a style preference. Resolving an unbound `redis` does not fail: the
phpredis extension ships a class called `Redis` and PHP class names are
case-insensitive, so the container builds the extension class — and the `Redis`
facade caches whatever it is handed as its root for the rest of the process. A
correct installation then throws

```
Error: Call to undefined method Redis::connection()
```

from *any* code in that worker, including Horizon, queues and the cache. If you see
that message, something in the application — not this package — used `Redis::` before
the Redis provider registered.

## Health endpoint

The package ships `DatabaseHealthController`, which runs one real query on the
connection it follows and reports that connection's replica weights, share %, health,
the active formula, store state and whether pgcat flipping is active. Route it
yourself and protect it:

```php
use Uak35\WeightedDbManager\Http\Controllers\DatabaseHealthController;

Route::get('/health/db', [DatabaseHealthController::class, 'index'])
    ->middleware('auth.basic');
```

### The readiness probe

A load balancer or a kubelet asks a different question at a different cadence — should this pod be
sent traffic, asked every few seconds — so the same controller answers it as a second action. Point
the probe at `readiness()`, which returns the pool probe and a status and nothing else:

```php
Route::get('/ready', [DatabaseHealthController::class, 'readiness']);
```

| key | what it is |
|---|---|
| `status` | `ok`, or `degraded` when the pooler refuses a pool the configuration declares — the one state that takes the pod out of rotation |
| `pool_probe` | the block [below](#every-block-and-every-key-in-it) publishes as `pool_probe`, from the same call, so a load balancer and a dashboard cannot disagree about one container |

What it deliberately does not do is the reason it is a second action. It runs no query and opens no
database connection, so a pod whose database is unreachable is not evicted by a probe that was never
about the database — every request already reports that for itself. It reads no replica summary, no
state store, no boot audit and no schedule, and it writes no log line, because a probe polled every
few seconds would turn one failure into a flood. It costs one console read when
`swrr.pgcat.pool_probe.enabled` is armed, and nothing at all when it is not.

The status rule is the one `/health/db` already applies to that block: `503` only on `failed`. A
probe this installation has not armed asked nothing (`applicable: false`), a pooler that answered
nothing at all is `warned` rather than failed, and both judgements wait for the boot window to close,
so a starting pod is never failed. Leave `auth.basic` off this route: a kubelet sends no credentials,
and the body carries pool names, the address the packets went to and the pooler's own sentences — the
console credential the probe may send is never published.

### Every block, and every key in it

The object is a contract with the programs that read it — an alert rule comparing `flip.failed`, a
deploy gate running `jq -e '.pinned.ok'` — and none of them fails when a block is renamed: they read
`null`, which this payload uses for the documented nothing. So every path it publishes is tabulated
twice, here and in [docs/health-payload.md](docs/health-payload.md), and
`DatabaseHealthControllerTest::test_every_block_and_key_the_payload_publishes_is_documented` reads
both tables and a real payload: a block or key added, renamed or dropped without both tables is a
failing test, in either direction. Keys are listed once each and compared as a set, so the set is
the contract rather than the order the array literal happens to have. An em dash marks a path whose
value is a scalar, a list, or an object documented under another heading, and `<connection>` is the
one name the payload chooses at runtime: `replicas` is keyed by the connection the package follows.

| path | keys | what it is |
|---|---|---|
| `status` | — | `ok`, or `degraded` when one of the blocks below fails — the field a monitor pages on |
| `pinned` | `checked`, `connection`, `driver`, `error`, `host_ip`, `latency_ms`, `ok`, `query`, `refused`, `source` | the one real query, on the connection the package follows, and the driver's own answer — the block `status` rests on |
| `connector` | `binding`, `connection`, `connection_class`, `connection_driver`, `connection_error`, `connector`, `driver`, `error`, `factory`, `factory_error`, `resolver`, `resolver_applied`, `source` | the class that builds that connection's PDO, reported and never judged |
| `replicas` | `<connection>` | a map holding the one connection the package follows |
| `replicas.<connection>` | `cpu_factor`, `degraded`, `formula`, `next_mode_change_at`, `primary_store`, `ram_factor`, `read_mode`, `replicas`, `resolver_cache_size`, `store`, `store_healthy` | that connection's replica summary: weights, mode and store, as `db:replica-status` prints it |
| `pgcat` | `armed_reason`, `configured_enabled`, `connection`, `deferred`, `driver`, `driver_supported`, `enabled`, `last_mode`, `mismatch`, `reader_window`, `reason`, `resolver_mode`, `schedule`, `warning`, `window` | the flipper's own snapshot, the array `db:pgcat-flip --status` shows |
| `pgcat.reader_window` | `applied`, `deferred`, `direction`, `expected`, `failed`, `in_step`, `reason` | whether the pooler is on the variant the reader windows are asking for |
| `pgcat.deferred` | `active`, `at`, `mode`, `pools`, `reason` | the readers transition this container has deferred onto the writer fallback, and why |
| `pgcat.schedule` | `applicable`, `age_seconds`, `last_beat_at`, `not_judged`, `reason`, `stale`, `stale_after_seconds` | the schedule record's beat, read off the state file the entry writes |
| `pgcat.window` | — | the boot window inside the snapshot — the same array as `flip.window` |
| `flip` | `applicable`, `failed`, `reason`, `window` | the boot-window verdict, and the one pgcat reading the status rests on |
| `flip.window` | — | the boot window, documented key by key under [The window block](#the-window-block-every-key-it-publishes) |
| `schedule` | `applicable`, `age_seconds`, `causes`, `failed`, `interval_minutes`, `last_beat_at`, `missed_runs`, `not_judged`, `reason`, `stale_after_seconds` | whether anything is still running the entry that moves the mode, and why not when it is silent |
| `reader_window` | `applicable`, `applied`, `deferred`, `expected`, `failed`, `reason` | the window verdict alone, for a reader that does not want the flipper's snapshot |
| `pool_probe` | `address`, `admin`, `answered`, `applicable`, `control`, `discriminates`, `enabled`, `failed`, `host`, `judged`, `pools`, `port`, `reason`, `verified`, `warned` | what the running pooler holds, and whether a pool the application reads from is missing |
| `pool_repairs` | `applicable`, `count`, `in_window`, `judged`, `last_at`, `ledger`, `max_repairs`, `reason`, `warned`, `window_seconds` | how often the container has had to repair a pool, whether that rate is past the threshold, and the repairs themselves as a small ledger — the one block that warns rather than fails |
| `audit` | `available`, `checked_at`, `count`, `counts`, `current`, `error`, `findings`, `oldest`, `scope`, `severity`, `store_probe` | the boot audit's standing findings, as `db:doctor` reads them, and whether the record is still being written |
| `audit.counts` | `error`, `warning` | the standing findings by level |
| `audit.scope` | `app_env`, `connection`, `driver`, `source` | what the boot that wrote them was running as |
| `audit.current` | `available`, `count`, `counts`, `error`, `findings`, `severity` | the same audit re-read live by this process, which is not the same thing as what is on record |
| `audit.current.counts` | `error`, `warning` | the live findings by level |
| `audit.store_probe` | `age_seconds`, `applicable`, `interval_minutes`, `last_probed_at`, `missed_cadences`, `not_judged`, `probe_seconds`, `reason`, `stale`, `stale_after_seconds` | the age of the record's probe stamp — whether the audit is still being written, the window it is judged against, and why nothing is judged when nothing is |
| `errors` | — | a list of sentences naming what this process could not do, which no block above owns |

### It is about one connection: the one the package follows

The subject is `db-manager.swrr.connection` — else `database.default` — resolved once for the whole
payload, so the connection summarised and the connection queried are the same name, and it is the
same name the pgcat gate, the flipper, `db:replica-status` and `db:doctor` read. It is deliberately
*not* every key of `database.connections`: a host application with eight profiles does not have
eight weighted connections, and seven of them are not this package's to report on. Walking that
list also made the endpoint's own status depend on them — each connection with a declared `read`
list was probed with `getPdo()`, so a replica behind any *other* profile that did not answer turned
a healthy followed connection into a `degraded` payload, and a monitoring rule on `status` paged for
a database the package has nothing to do with.

Two fields answer "which connection is this about": `pinned.connection`, and `pinned.source` — the
config key the name came from, so an operator can tell an installation that named one from the
package falling back. `replicas` keeps its shape (a map keyed by connection name) and now holds
that one entry, so a gate reading `.replicas.<name>` is unaffected. To ask about a connection the
package does not follow, ask the command that takes one: `php artisan db:replica-status
{connection=…}`.

### The status is a query, not a store

Every other field of this payload is a reading — of configuration, of the weighted
resolver's bookkeeping, of the state store — and all of them can be well while the
database is not. The endpoint was observed answering `200 "status":"ok"` with every
`replicas` array empty, because the connection it follows declares no `read` list for
the replica probe to open, while application queries were failing with
`SQLSTATE[08006]`. A Redis store that answers is not a database that answers, and a
deploy gate promoting on it is promoting on the wrong fact.

So the controller runs one statement — `select 1` — on the connection
`ActiveConnection::resolve()` names (`db-manager.swrr.connection`, else
`database.default`, the same call the pgcat gate and `db:doctor` make), through the
application's own path, so a failure is the failure a request would have had. The
answer is the `pinned` block, `status` is `ok` only when it came back, and the block
carries the connection, its driver, the config key the name came from, the query, the
latency, the driver's own error when there is one, and the address of the host that
answered:

```json
{
    "status": "degraded",
    "pinned": {
        "connection": "pgsql_proxy",
        "driver": "pgsql",
        "source": "db-manager.swrr.connection",
        "query": "select 1",
        "checked": true,
        "refused": null,
        "ok": false,
        "latency_ms": 48.41,
        "error": "SQLSTATE[08006] [7] connection to server at \"localhost\" (::1), port 5432 failed: fe_sendauth: no password supplied (Connection: pgsql_proxy, SQL: select 1)",
        "host_ip": "10.0.3.17"
    }
}
```

`swrr.health.pinned_query` turns the query off — its default is on, and `checked` is
what says whether it ran: `false` with `ok: null` means *no query was asked*, which is
a different statement from *the query passed*, and anything reading this endpoint as a
signal should read that flag rather than the status. A switch written as something that
is neither on nor off resolves to the default and is reported as `refused`, so a typo
cannot be what silences the check. On a large installation the query is one statement on
one connection per poll, which is the cost this endpoint is worth: the alternative is a
load balancer promoting a revision that cannot reach its database.

The block also names where the request was answered. `pinned.host_ip` is the IPv4 address of
`swrr.health.host_interface` — `eth1` unless the installation names another — on the serving host,
read with PHP's own `net_get_interfaces()` — no shell, no `ip`, no DNS — so two responses can be
told apart when a load balancer, a rolling deploy or a pooler per replica is in front of the route.
Behind a proxy it is still the container's address, not the caller's and not the node's. It is
`null` when that interface cannot be read: absent (Docker's default bridge names it `eth0`, so an
installation there sets the key), down, IPv6-only, link-local only (`169.254.0.0/16`, where DHCP
failed), or the runtime has disabled the function. `null` is a reading rather than a failure — it
never moves `status` — and it is deliberately not guessed from the hostname, from a connected
socket or from another interface. The field is present whether or not `swrr.health.pinned_query`
left the query on, because it describes the host rather than the statement. The decision, the
rejected alternatives and the deployment check are in
[docs/health-host-ip.md](docs/health-host-ip.md).

### The class that builds the connection

`connector` is the reading `db:doctor`'s `connector` row prints, published here so an installation
that replaced the framework's PostgreSQL connector is visible to a monitor rather than only to a
preflight. Two things can be replaced and neither is in configuration: a `db.connector.pgsql`
binding is what `createConnector()` takes first, and `Connection::resolverFor('pgsql', …)` replaces
the class every pgsql connection is built as. So an installation whose option path only reaches
PDO because its own connector adds it reads exactly like one whose options never arrive.

```json
{
    "connector": {
        "connection": "pgsql_proxy",
        "source": "db-manager.swrr.connection",
        "driver": "pgsql",
        "binding": null,
        "factory": "Uak35\\WeightedDbManager\\Database\\Weighted\\WeightedConnectionFactory",
        "factory_error": null,
        "connector": "Illuminate\\Database\\Connectors\\PostgresConnector",
        "error": null,
        "connection_class": "Illuminate\\Database\\PostgresConnection",
        "connection_driver": "pgsql",
        "connection_error": null,
        "resolver": null,
        "resolver_applied": null
    }
}
```

| key | what it is |
|---|---|
| `connection`, `source` | the connection the package follows and the config key its name came from — the pair `pinned` carries |
| `driver` | that connection's driver, which is what decides the connector |
| `binding` | `db.connector.<driver>` when the container holds one — the first branch `createConnector()` takes — or `null` for the framework's own map |
| `factory`, `factory_error` | what `db.factory` resolved to, and what it said when it could not be asked at all |
| `connector`, `error` | the class the factory would build, or the framework's own sentence for why it builds none (`A driver must be specified.`, `Unsupported driver [oracle].`) |
| `connection_class`, `connection_driver`, `connection_error` | the class the followed connection resolves to, its driver, and why it could not be built |
| `resolver` | the driver whose class an installation replaced with `Connection::resolverFor()`, or `null` when none is registered |
| `resolver_applied` | whether the connection in use was built through that resolver; `false` is a resolver registered after the connection was built, which no configuration and no other field here can show |

Two rules hold. A key that does not describe this installation is `null` rather than absent, so a
monitor compares `binding` and `resolver` with `null` instead of interpreting a class name — and a
payload whose key list depended on the answer could not be compared with the state before it. And
the block never moves `status`: a replacement is the framework's extension point and `db:doctor`
passes it too, so a rule that paged on "somebody bound a connector" would page on a supported
configuration. A connector that cannot be built is already a connection that cannot answer, which
is `pinned`'s failure to report.

The reading constructs the connection object — and an installation's connector, whose constructor
belongs to the application that wrote it — but resolves no PDO closure, so it opens no socket: one
object per poll rather than one connection. It is
`Uak35\WeightedDbManager\Support\ConnectorInUse`, the class the preflight's row reads, so the two
surfaces cannot name different classes for one installation.

Alongside it the payload carries one `pgcat` block — the same
snapshot `db:replica-status` prints and `db:pgcat-flip --status` shows, so the three
cannot disagree about whether flipping is active:

```json
{
    "status": "ok",
    "pinned": {
        "connection": "pgsql",
        "driver": "pgsql",
        "source": "database.default",
        "query": "select 1",
        "checked": true,
        "refused": null,
        "ok": true,
        "latency_ms": 1.21,
        "error": null,
        "host_ip": "10.0.3.17"
    },
    "replicas": {
        "pgsql": {
            ".": "."
        }
    },
    "pgcat": {
        "enabled": true,
        "configured_enabled": true,
        "connection": "pgsql",
        "driver": "pgsql",
        "driver_supported": true,
        "resolver_mode": "readers",
        "last_mode": "readers",
        "reason": null,
        "armed_reason": "pgcat flipping armed: swrr.pgcat.enabled = true and connection \"pgsql\" uses driver \"pgsql\"",
        "mismatch": false,
        "warning": null
    },
    "audit": {
        "available": true,
        "count": 1,
        "severity": "error",
        "counts": {"error": 1, "warning": 0},
        "oldest": "2026-09-21T08:15:00+00:00",
        "findings": [
            {
                "key": "swrr.reader_windows.refused",
                "level": "error",
                "warning": "reader_windows[0] is \"10:00-14:20\". Refused: each window must be an array …",
                "resolution": "swrr.reader_windows is readable again: every entry is a window …",
                "first_reported_at": "2026-09-21T08:15:00+00:00",
                "age_seconds": 345600,
                "age": "4 days",
                "context": {"rejected_windows": [{"at": "[0]", "entry": "\"10:00-14:20\""}]},
                "scope": {
                    "connection": "sqlite",
                    "driver": "sqlite",
                    "source": "db-manager.swrr.connection",
                    "app_env": "sqlite-live"
                },
                "current": {"evaluated": true, "standing": false, "scope_matches": false}
            }
        ],
        "error": null,
        "checked_at": "2026-09-30T09:41:02+00:00",
        "scope": {
            "connection": "pgsql_proxy",
            "driver": "pgsql",
            "source": "db-manager.swrr.connection",
            "app_env": "production"
        },
        "current": {
            "available": true,
            "count": 0,
            "severity": "none",
            "counts": {"error": 0, "warning": 0},
            "findings": [],
            "error": null
        },
        "store_probe": {
            "applicable": true,
            "last_probed_at": "2026-09-30T09:40:31+00:00",
            "age_seconds": 31,
            "stale": false,
            "stale_after_seconds": 300,
            "missed_cadences": 5,
            "probe_seconds": 60,
            "interval_minutes": 1,
            "reason": null,
            "not_judged": null
        }
    },
    "errors": {}
}
```

The `audit` block is the boot audit's standing findings: the settings that read as on
but cannot act, each with the sentence the boot log carried for it, the level it was
logged at, and how long it has stood — `age` in words, with `age_seconds` for a monitor
that would rather do the arithmetic. `count` and `oldest` save a dashboard from walking
the list.

`store_probe` answers the question the findings cannot: is the record still being *written*?
A record nothing writes goes on describing an installation that no longer exists, and because
the findings are read out of that same file their silence is not evidence of anything — the one
field a healthy installation moves on its own is `store_probed_at`, so its age is the reading.
The block publishes that age (`age_seconds`, with `last_probed_at` for a reader that would
rather have the moment), the window it is judged against (`stale_after_seconds`, decomposed into
`missed_cadences`, `probe_seconds` and `interval_minutes` so a monitor can say *how* late a
stamp is), and `stale` with the sentence in `reason` when it is past that window. `stale` is
`null` where the age is nobody's fault — probing switched off, a record that cannot be written,
an in-process store, a schedule that is not armed, a record holding no stamp — and `not_judged`
says which; the window is published in those states too, because it is what the installation was
asked to tolerate rather than a conclusion about it. The rule is `src/Support/ProbeStamp.php`,
the one `db:doctor`'s `probe stamp` row decides by, so a monitor and the command cannot disagree
about an installation in silence.

Like the findings beside it, none of it moves `status`: an audit nobody is writing is a
configuration that is no longer being described, not a database that cannot answer.

### What the installation recorded, and what this process sees

The block is two readings of the same settings, and both are there on purpose. `findings` is the
record — what this installation has been claiming, dated from the first boot that wrote it down —
and `current` is a second reading taken while building *this* response, with every recorded
finding annotated under its own `current`.

| field | meaning |
|---|---|
| `scope` | the connection, its driver, the rule that named it and `app.env` that this process resolved while answering — read through the same `ActiveConnection::resolve()` the pgcat gate and the flipper make, so a scope cannot name a connection the package is not following |
| `checked_at` | when the live reading was taken |
| `current` | the audited settings as they read *now*, in the record's own vocabulary — `count`, `severity`, `counts` and the sentences — with `available: false` when there is no live reading to make at all |
| `findings[].scope` | the scope the finding was **recorded** in |
| `findings[].current.evaluated` | whether this process looked at that key. `false` for the one key it cannot answer without paying for a probe (`swrr.primary_store.unreachable`) |
| `findings[].current.standing` | whether the key reads on here — `null` when `evaluated` is `false`, because *nothing asked it* is not the same claim as *it reads well* |
| `findings[].current.scope_matches` | whether the boot that wrote the finding and this process resolved the same scope. `null` when either side is unknown |

The pair exists because a record is per installation while a boot is per process. One installation
has many boots — a migration container, a queue worker, the web process — and they do not
necessarily resolve the same connection or the same environment. A deployment that migrates under
another environment before its web process starts is the concrete case: its findings name a
connection and a Redis host that are not the deployment's, and publishing that sentence beside a
`pgsql_proxy` payload made it read as a problem on the instance answering the request. It now reads
as exactly what it is — `scope_matches: false`, `standing: false`, and the scope it *was* written
in — without the record itself changing: the finding is still dated, still carries its sentence, and
is still closed out by the boot that finds it gone. The live reading costs a handful of
configuration reads and stats and never opens a socket; the one check that needs the network is the
one it deliberately does not make.

`severity` and `counts` are the machine-readable half, and the reason the block is
alertable at all: a level per finding can only be used by a reader that walks the list and
compares strings. `severity` is the loudest level standing — `error` when at least one
finding is a value the package **refused** (malformed input it will not guess at, which is
what the installation is running without), `warning` when the loudest is a setting that
reads as on but cannot act, and `none` when nothing stands — so the distinction between the
two kinds of finding is one field:

| alert | rule |
|---|---|
| page — a refused value is standing | `severity == "error"` (or `counts.error > 0`) |
| ticket — a setting reads as on but cannot act | `severity == "warning"` |
| the audit stopped reporting | `available == false` |
| page — nothing has written the audit record for five cadences | `store_probe.stale == true` |

The rest of it — the same three rules as paste-able patterns, what a load balancer's status
code does and does not cover, and how to tell an installation's fault from the package's once
a page has fired — is in [Alerting: a cookbook](#alerting-a-cookbook).

`counts` carries the same distinction per level, with both keys always present so a rule
can be written as `counts.error > 0` rather than as a lookup that might be missing. Levels
are compared exactly: the audit logs at two of them, and anything else in a hand-edited
record reads as the quieter one rather than being upgraded into a claim the record cannot
support.

The same rule is in the boot log, so a monitor that would rather read lines than poll every
host does not have to poll this route at all: every line the boot audit writes carries the
level it was written at as `severity`, in the payload beside the `finding` key — a refused
value still standing is `severity: "error"`, the same comparison this route's `severity`
answers, and the finding is logged by the boot that first sees it and again once
`swrr.audit.finding_seconds` has passed — a configuration state is not news on every
request. It is in the payload rather
than left to the channel's own level because how a level is spelled belongs to whatever
handler is configured (`production.ERROR` in the default line log, `level_name` under a JSON
formatter, a priority number in syslog), and because `ERROR` there is every error the
application ever logs. The line that *closes* a finding is written at `warning` whatever the
finding stood at, and carries `resolved: true` — arriving at a working configuration is good
news either way — so a pager written per finding key stops on the very line that repairs it.
The decision, and the seven shapes it was weighed against, are in
[docs/boot-audit-log-severity.md](docs/boot-audit-log-severity.md).

`available` is `false` when no record could be read, and `error` — present either way,
`null` whenever the record was read — says which of the two that was: `null` with
`available` `false` means the package's provider is not registered, and a set `error` means
the file is there and is not a record. The message names the file and what is wrong with it
(`…/audit.json is not JSON (Syntax error)`, `…/audit.json is empty`, `…/audit.json does not
hold a map of findings`), because an operator who is told only "unreadable" has been sent to
a file to guess. Neither is a claim about the installation, so the summary stays
`severity: none` — nothing is *known* to stand rather than nothing being wrong.

The same list is printed by `db:replica-status`, so a misconfiguration is visible from
a terminal as well as from a dashboard — and both surfaces render one accessor,
`BootAudit::reported()`, so they cannot disagree about the record either, including when
there is none: the command prints `Audit: not registered` where the payload answers
`available: false` with `error: null`, and `Audit: unreadable — <file> is not JSON …` where
the payload answers with a set `error`, instead of the silence that used to leave "no audit
installed" and "an audit with nothing to say" indistinguishable in a terminal. A record that
cannot be read is not rounded into "nothing standing" either, which would have been the one
answer the file contradicts. It
deliberately does not move this endpoint's
`status`: a configuration that cannot act is not the same claim as a database that
cannot answer, and whatever polls this route should keep believing the second one.

Where a standing finding is published, which surfaces were rejected (a command of its
own, a second endpoint, an eviction-worthy status code) and why is recorded in
[docs/boot-audit-surfaces.md](docs/boot-audit-surfaces.md).

`reason` is the sentence to alert on when `enabled` is `false`, and `null` whenever
flipping is active. `armed_reason` is its mirror image — the proof of *why* it is
active, naming the switch and the driver that both passed. Exactly one of the two is
`null`.

The one combination that deserves attention of its own is a switch that is on for a
connection pgcat cannot front. The flipper is correctly inert — there is no pool to
swap — but nothing will ever flip, so `mismatch` is `true` and `warning` carries the
sentence:

```json
{
    "status": "ok",
    "pgcat": {
        "enabled": false,
        "configured_enabled": true,
        "connection": "sqlite",
        "driver": "sqlite",
        "driver_supported": false,
        "reason": "pgcat is PostgreSQL-only; connection \"sqlite\" uses driver \"sqlite\", so pgcat flipping is disabled",
        "armed_reason": null,
        "mismatch": true,
        "warning": "swrr.pgcat.enabled is true but pgcat will never act: connection \"sqlite\" uses driver \"sqlite\", and pgcat only fronts PostgreSQL. Set swrr.pgcat.enabled = false, or point database.default at the pgcat-fronted connection."
    }
}
```

A flipper that cannot act does **not** make the endpoint unhealthy — on MySQL there
is nothing to flip, so `status` stays `ok` — and when the provider is not registered
the block is `null`. Neither does the boot audit: a configuration that cannot act is not
a database that cannot answer. The query above is the only field that decides the status,
which is why the endpoint is safe to point a deploy gate at.

## Alerting: a cookbook

Nothing here pages anybody by itself: `severity`, `status` and the blocks around them are
readings, and the alert is the application's to write, because only the application knows who
should be woken. This is the whole of it — the comparisons to paste, and the one question a
page has to answer before anything is done about it.

### The log: three rules, written against the payload

Every line the boot audit writes carries `severity` — the level it was written at — and
`finding`, the setting it is about, in the payload beside the message. So a rule selects on
the payload rather than on the message, and rather than on whatever the channel calls its
level. Under a JSON handler the line is:

```json
{"message":"[WeightedDB] reader_windows[0] is \"10:00-14:20\". Refused: …","context":{"severity":"error","finding":"swrr.reader_windows.refused"}}
```

| what to do | the condition | what it means |
|---|---|---|
| page | `severity == "error"` | a value the package refused to interpret is standing: the installation is running without it |
| ticket | `severity == "warning"`, no `resolved` | a setting that reads as on but cannot act |
| stop the page | `severity == "warning"`, `resolved == true` | the finding cleared — the line the pager stops on. A standing finding is logged by the boot that first sees it and then once per `swrr.audit.finding_seconds`, so the last line per `finding` is still the state, and no other state is needed |

The two patterns below are the same rule, and which one applies is the handler's shape: a
JSON channel makes the payload the line, while the default line handler appends it, so there
the rule is a substring match. The substring is also the one you can test by hand:

```
{ $.context.severity = "error" }                  # CloudWatch metric filter, JSON channel
{app="api"} | json | context_severity="error"     # Loki — the JSON parser flattens context
```

```sh
grep -c '"severity":"error"' storage/logs/laravel.log    # the page, default line handler
grep -c '"resolved":true' storage/logs/laravel.log       # and the clears
```

### The endpoint: the status code, then the six things it does not cover

Point a load balancer, an ECS health check or a deploy gate at the route and read the status
code: `200` means the one real query on the pinned connection answered, `503` means it did
not — or that one of the verdicts a query cannot reach says the container is not the shape the
configuration asked for: the boot window's convergence, the reader windows' step, the pool the
pooler holds, and the schedule that moves the mode at all. Each of those is narrow by design, so a
healthy deploy never sees `503` from one. Every *other* field in the payload is a reading, and a
rule that reads it has to be written by whoever needs it — which is what makes the route safe to
gate on. The first row below is the status code's own fact, spelled out again because a rule that
reads it can say *why*:

| the rule | what it means | what to do |
|---|---|---|
| `pinned.checked == false` | the query is switched off (`swrr.health.pinned_query`), so the status code is answering a question nobody asked | ticket: a monitor believes this route is protected when it is not |
| `pinned.ok == false` | the connection cannot answer — the status code says this too, but a rule that reads it can name the driver's own `error` | page |
| `replicas.*.degraded == true` | this worker is serving reads from the in-process store: its rotation is no longer shared with its siblings | page |
| `replicas.*.store_healthy == false` | the primary store is unhealthy — reads are falling back, one pick at a time | page |
| `audit.severity == "error"` | a refused value is standing: the same comparison as the log rule, polled instead of streamed | page |
| `audit.available == false` | nothing could be read at all — `error` null is a provider that is not registered, a set `error` is a record that is not a record | ticket / page, and the next table says which |
| `pgcat.mismatch == true` | flipping is armed where it can never act: there is no pool to swap | ticket |
| `schedule.failed == true` | the per-minute entry has stopped producing runs, so the mode is the last one a flip wrote and the boot window that would have noticed it answered once and will not answer again | page |

The whole of it as one gate, for a cron job, a sidecar or a deploy step. `curl` without
`--fail`, because the body is what the rules read — and the audit is left out on purpose rather
than by omission, which is the one commented line:

```sh
curl -sS "$HEALTH_URL" | jq -e '
  .pinned.checked and .pinned.ok
  and ([.replicas[].degraded] | any | not)
  and ([.replicas[].store_healthy] | all)
  and (.pgcat.mismatch != true)
  # and (.audit.severity != "error")   # a page, not a reason to hold a deploy
'
```

With no monitor at all, the same facts are on the terminal: `php artisan db:replica-status`
prints the store state and the audit list, and `php artisan db:doctor --strict` is a release
gate that exits non-zero on any row that warns or fails.

### The audit's live half: does it still stand here, or only in the record?

`audit.severity` is the *record*: what this installation's boots have reported and no boot has
closed out yet. It is per installation, and it says nothing about which process is reading it — a
migration container, a queue worker and the web process share one record and do not necessarily
resolve the same connection or the same environment, so an entry can be true of the boot that wrote
it and false of the host printing it. `audit.current` is the other half: the same audited settings,
read again **in the process answering the request**, with the one check that needs a socket left out.
Both are published because they answer different questions, and a rule that reads only the record can
page an instance for a finding that was never about it.

The per-finding `current` object is where the two are compared. `evaluated` is `false` for a key this
process deliberately did not look at — the store probe, because a failed PING is a connect timeout —
and only then is `standing` `null`; `standing` is whether this process re-derived that finding now;
and `scope_matches` compares the scope the entry was written in with the scope reading it.

| what to do | the condition | what it means |
|---|---|---|
| page | `audit.current.severity == "error"` | a refused value reads as refused **here**, re-derived by this process rather than only remembered |
| page, named | `audit.findings[].current.standing == true` | the key the record holds, re-reported here, so the entry and this process agree |
| ticket the scope's owner, do not page here | `audit.findings[].current.scope_matches == false` | the entry was written by a boot on another connection or environment: it is true about *that* scope, and this process is not it |
| re-check, do not read it as cleared | `audit.findings[].current.evaluated == false` | nothing here asked this setting, so its silence is not evidence of repair |
| ticket | `audit.current.available == false` | the live half did not run here at all, so there is no "here" to compare with |

The rule that pages on this process rather than on the record, for the same cron job or sidecar as the
gate above:

```sh
curl -sS "$HEALTH_URL" | jq -e '
  # the live half of the audit: a finding written in another scope must not page this instance
  .audit.current.severity != "error"
'
```

And the line that hands the other case to whoever owns it — the scope the entry was written in, which
is what an operator needs before anything is done about it:

```sh
curl -sS "$HEALTH_URL" | jq -r '
  .audit.findings[] | select(.current.standing != true)
  | "\(.key) (\(.level)) recorded in \(.scope.connection)/\(.scope.app_env) — here: evaluated=\(.current.evaluated) same_scope=\(.current.scope_matches)"
'
```

`audit.scope` is the scope reading this payload — `connection`, `driver`, the rule that named it, and
`app_env` — and `audit.checked_at` is when the live half was taken, so a rule can say how stale its
"here" is. Neither moves `status`: the live half is a reading, and `status` stays the pinned query's.

### The audit record: has anything written it lately?

A finding is a claim about a configuration, and a configuration that stays still is usually a
configuration that is fine — which is why the file records no date of its own, and why a record
nothing writes goes on describing an installation that no longer exists. `store_probed_at` is the
one field a healthy installation moves on its own: a boot that finds the probe due sends it and
writes the time. `audit.store_probe` publishes its age, judged against the wider of
`swrr.audit.store_probe_seconds` and the schedule's `interval_minutes`, five misses over, so `stale`
is `true` only where something was expected to write and did not.

`stale` is `null` in every state where nothing asked the question, and `not_judged` names which: no
boot audit registered (`applicable: false`, and there is no record to age), probing switched off, a
record that cannot be written, an in-process store, a schedule that is not armed, or a record that
holds no stamp yet. A rule therefore reads `stale` and nothing else, and a `null` is not a pass — it
is a reading nobody took.

| what to do | the condition | what it means |
|---|---|---|
| page | `audit.store_probe.stale == true` | nothing wrote the record for five of the runs that should have: the schedule that boots the installation has stopped, or its runs write a state directory this installation does not read |
| ticket | `audit.store_probe.applicable == false` | no boot audit is registered, so this route publishes no age at all — whatever the block says beside it, no record is being kept |
| re-check, do not read it as healthy | `audit.store_probe.stale == null` | nothing asked the age here — `not_judged` names the state, and a null beside a frozen record is `db:doctor`'s `store probe` row rather than this rule |

That stall alone, for the same cron job or sidecar as the rules above:

```sh
curl -sS "$HEALTH_URL" | jq -e '
  # the audit that stopped being written: stale is null where nothing asked the question
  .audit.store_probe.stale != true
'
```

### The page: the installation's fault or the package's?

A refused value and a defect in the package both arrive at `severity: "error"` — deliberately,
because a defect nobody reports is worse than a page somebody triages. Triage is mechanical,
and it is three fields: a `finding` key names an owner, and the payload either carries a
setting's own evidence or the keys that mean something else happened.

| what arrives | how you know | whose it is |
|---|---|---|
| a `swrr.*` setting was refused | the message quotes the value, and the context carries none of `levels`, `kept` or `lock` | the installation's: the fix is `config/db-manager.php` |
| "Two findings this boot share the key …" | the context carries `levels` — two branches of the package produced one key | the package's: no configuration can repair it, and the record keeps the louder of the two |
| "The audit record changed while this boot was running …" | the context carries `kept` and `keys_this_boot_read` | the installation's: two boots in flight were running different configurations, so the entry is kept rather than wrong — it stands until a boot evaluates the key cleanly with nothing re-reporting it |
| "The audit record lock could not be taken …" | the context carries `lock` and `attempts` | the host's: the record's directory would not accept the lock file, or another boot held the lock longer than this one waits — the merge ran unserialised, which is the one write left that can lose an entry |
| `audit.available: false` with `error` set | the message names the file and what is wrong with it (`… is not JSON (Syntax error)`, `… is empty`, `… does not hold a map of findings`) | the installation's: a path, a permission, or half a write |
| `audit.available: false` with `error: null` | there is no record and no reason — nothing was read because nothing is registered | the installation's: the package's provider is not registered |
| a line with **no** `finding` key | `[WeightedDB] Degraded to the in-process SWRR store.` and its siblings, which carry `connection`, `store` and a `reason`/`error` instead | the store's: no boot audit is involved, and this is the degradation described above |

A refused value is the only row whose repair is a configuration change, and the repair is
reported rather than inferred: the record keeps a finding until a boot stops reporting the key,
and that boot logs the resolution at `warning` with `resolved: true` — so the page on a setting
closes itself, and a page that never closes is a defect or a file.

## Artisan commands

All seven are registered by the provider.

| Command                                                                      | Purpose                                                                                                       |
|------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| `php artisan db:doctor {connection?} [--strict] [--json] [--config-file=path] [--connection-only] [--no-runtime-paths] [--real-test] [--contract]` | Preflight: check an installation end to end before traffic arrives - a bare run inspects the connection the package follows (`db-manager.swrr.connection`, else `database.default`), a name inspects that connection - vet one config file, a container that has no store, supervisor or database, before they are installed, leave the entrypoint-created path rows out of such a run, ask the followed connection for one real query, or judge the deployment contract's requirements as rows |
| `php artisan db:replica-status {connection=pgsql} [--json]`                  | Table of host, weight, share %, health, plus formula, store backend, pgcat state and the boot audit's standing findings |
| `php artisan db:probe-replicas {connection=pgsql} [--json]`                  | `SELECT 1` against every replica and feed results to `HealthMonitor` (schedule every 30 s)                    |
| `php artisan db:pgcat-flip [--status\|--watch\|--dry-run\|--force-mode=] [--pool-probe] [--interval=] [--json]` | Keep `pgcat.toml` in step with the reader/writer window — a no-op unless the current connection is PostgreSQL. `--pool-probe` is a `--status` reading: it asks the running pooler about its pools instead of staying offline |
| `php artisan db:pgcat-window-flip --mode=readers\|writer --at=HH:MM[:SS] [--json]` | One firing of a reader-window task: probe the mode's target, then apply it at the boundary (scheduled by the provider as `activate_readers` and `deactivate_readers`) |
| `php artisan db:scheduler-watchdog [--strict] [--json]`                      | Fail when the schedule has stopped running the per-minute flip — for a container's own healthcheck, so a silently dead cron line cannot go unnoticed |
| `php artisan db:pgcat-metrics [--strict]`                                    | The pool probe's verdict as Prometheus text exposition — one `swrr_pgcat_pool_present{pool}` per declared pool — refreshed by a textfile collector or gated on with `--strict` |

```php
// routes/console.php
Schedule::command('db:probe-replicas')->everyThirtySeconds()->withoutOverlapping()->runInBackground();
```

Each probe opens a throwaway single-host connection (the pooled `read`/`write`
lists are stripped) and purges it afterwards, so probing never feeds the weighted
pool it is measuring. Diagnostics go to the replica's own `host:port` key, the
same key `WeightResolver` uses.

`db:pgcat-metrics` is the one command here whose stdout is a document rather than a report: the
pool probe's verdict in Prometheus text exposition, so a pool the pooler has stopped holding can
page somebody long before a deploy discovers it. `swrr_pgcat_pool_present{pool="…"}` is `1` for a
pool the pooler holds, `0` for one it refused, and absent for one the reading could not prove — with
`swrr_pgcat_pool_probe_unverified` counting those, because an answer the pooler gives every name
proves nothing. The alert rules, the textfile-collector line, and why `--strict` is a separate
reader from the scrape are in [docs/pgcat-pool-metrics.md](docs/pgcat-pool-metrics.md).

### The flipper schedules itself

`db:pgcat-flip` is not yours to schedule. The provider registers it on the container's
schedule the first time that schedule is resolved — which is what `schedule:run` and
`schedule:list` do — so there is no entry to write into `routes/console.php`, and none to
forget to write. The entry is one event, on the cadence the settings below ask for (a minute by
default):

```php
$schedule->command('db:pgcat-flip')
    ->cron('* * * * *')            // interval_minutes: 1 — `*/5 * * * *` for five
    ->withoutOverlapping(2)
    ->createMutexNameUsing(fn (): string => 'framework/schedule-pgcat-flip-'.gethostname())
    ->name($name)
    ->appendOutputTo($log);
```

| Setting | Default | What it decides |
|---|---|---|
| `swrr.pgcat.schedule.enabled` | follows `swrr.pgcat.enabled` | Whether the entry is registered. A switch, read as one (`yes`/`no`, `on`/`off`, `1`/`0`), and a value that is neither resolves to `swrr.pgcat.enabled` and is reported at `warning` rather than obeyed — a typo must not be what stops the repair. |
| `swrr.pgcat.schedule.interval_minutes` | `1` | How often the flip runs, in whole minutes: `5` is a step of five in the minute field, so the entry runs at :00, :05, :10 … Raising it is a trade rather than a saving, because the attempts are bounded by the boot window and not by the cadence — see below. A value the minute field cannot hold — `0`, a negative, a non-number, or more than `59`, past which a step *wraps* rather than meaning what it says — resolves to `1` rather than being written into an expression that means something else. An installation that needs a cadence wider than an hour registers its own `db:pgcat-flip` entry, which the guard below leaves alone. |
| `swrr.pgcat.schedule.name` | `pgcat_flip` | What `schedule:list` shows the entry as, and what the duplicate guard matches against. |
| `swrr.pgcat.schedule.log` | `storage_path('logs/scheduled_tasks/pgcat_flip.log')` | Where each run's output is appended. The directory is created if it is missing: a command event runs through a shell redirect, and a log that cannot be opened is a command that never runs. |

Two Laravel conveniences are deliberately absent, because the flipper is container-local — it
replaces `/etc/pgcat/pgcat.toml` and talks to the supervisord in its own container:

- **`onOneServer()`** would let exactly one container flip per scheduled run and skip every other,
  leaving the rest running a configuration nobody maintains;
- **the mutex name `withoutOverlapping()` derives on its own** is `sha1(expression + command)`,
  which is the *same name in every container* when the cache store is shared — so one slow
  container would hold the lock for all of them.

`createMutexNameUsing()` scopes the name to the container, and the hostname being unreadable
falls back to a random suffix rather than to the empty string, which would put every container
back on one shared name. The authoritative serialisation is still the flipper's own `flock` on
`swrr.pgcat.lock_file` — container-local, needs no shared cache, and already what makes a
concurrent run return `skipped` rather than queueing. Not `runInBackground()` for the same
reason it is not for a doctor run: a failure belongs in the schedule's own log, not in a
detached process nobody reads.

An entry you wrote yourself is left alone rather than joined by a second one — the guard reads
the name *and* the command — so an installation upgrading from a version that asked you to paste
the entry keeps working, and should delete its own copy to get the package's name and log
handling. Two entries would be two `schedule:run` passes a minute, and the overlap protection of
one cannot serialise the other.

### How long the flip keeps trying: the boot window

The flip is scheduled — every minute by default — and stops at the end of a window measured from
the container's own boot — `swrr.pgcat.flip_window_seconds`, 480 (eight minutes) by default.
Without a bound, a pooler that will never come up is retried for as long as the container lives,
and a container nobody replaced looks busy instead of broken.

Eight is the number the window is chosen in: ECS reports a healthy container within six or seven
minutes of task start, so the window must not close before that, and eight attempts at the shipped
minute is far more than the first or second one a working flip needs. By the end of it the container
has either flipped to the writer-only configuration — the database that is always up — or the pooler
cannot be made to serve at all, and one more attempt cannot tell those apart.

**The window, and not the cadence, is what bounds the attempts.** An eight-minute window holds eight
runs at `interval_minutes: 1` and two at `5`; an interval at or past the window's own length is *one*
attempt. That is the trade the setting makes, and the reason to raise `flip_window_seconds` with it
rather than on its own: an installation that slows the cadence without widening the window has given
the pooler less time to be repaired, not less work to do.

- **Where the clock starts.** A file `entrypoint.sh` writes before the pooler is started, holding
  `date +%s` (`swrr.pgcat.boot_file`). Deliberately not the PHP process start, which is a different
  moment for every Octane and queue worker, and not "when the first flip ran", which cannot happen
  at all if the schedule is the thing that is broken. The startup writer creates the file once; the
  runtime only reads it, and needs an existing, readable file whose contents start with a positive
  timestamp. A readable stamp is valid even when the application cannot write it - ownership and an
  absent write bit are not faults - and the package never creates, re-stamps or changes its mode.
  A configured path that is missing, unreadable, empty or unparseable is a finding (`pgcat files`,
  the boot audit), and the window is not judged until a usable stamp can be read.
- **What stops.** At the deadline `db:pgcat-flip` returns `window_closed` and exits `0` without
  reading, writing, running or recording anything — the run did what it should have, and a
  scheduler must not see an error line every minute forever.
- **What fails.** `/health/db` reports `flip.failed: true` (HTTP 503) when the window closed and no
  run inside it reached a usable mode, and it logs the failure with the window beside it. The
  `reason` names which of the three ways it failed, because the repairs differ: the flip never ran
  (`db:pgcat-flip` is not scheduled, or cannot reach the flipper), every run inside the window
  failed (the pooler is the problem), or the flip only converged after the window had closed (the
  container was too slow).
- **What fails, one step later in the container's life.** `/health/db` also reports
  `reader_window.failed: true` (HTTP 503) whenever pgcat's own configuration is not the one the
  windows ask for, in either direction. Inside a reader window, a container that converged at boot
  and then stopped tracking the day serves every read from the writer, and no passing `select 1`
  says so. Outside one, a pooler still holding the readers config sends every read through it to a
  replica during the hours the fallback exists to keep them on the writer — both are the same
  evidence, that a boundary flip was asked for and never landed. `reader_window.applied` is read
  off pgcat's file rather than off the recorded mode, so a flip that aborted before it recorded
  anything is caught too, and `reader_window.expected` is what the windows ask for right now. The
  check is not judged at all on an inert flipper or on a permissive resolver (`reader_windows`
  unset), where `applicable` says so.
- **What fails, one step further along and only once the pooler has been asked.** With
  `swrr.pgcat.pool_probe.enabled` armed, `/health/db` reports `pool_probe.failed: true` (HTTP 503)
  when the pooler supervisord calls RUNNING holds no pool for a database the configuration declares
  — the state `pgcat mode` cannot see, because the file and the windows agree. The block carries
  what the pooler answered for every pool the configuration declares (`answered`, `missing`,
  `indeterminate` or `silent`, each with the pooler's own sentence) in `pools`, and `answered` is
  true only when every one of them is `answered` — a reading with an `indeterminate` pool is never
  a pass. The reading itself is the pooler's own inventory when it can be read: the
  admin console — `SHOW POOLS` on the same address under pgcat's `pgcat` database, authenticated
  with the `[general] admin_username` and `admin_password` of the file the pooler is running on —
  is asked first, and `pools` is built from its list as `admin`, so a declared pool that list does
  not carry is `missing` and the `reason` names the console rather than a refusal the pooler never
  made. That is the one place the probe sends a credential — the pooler's own, on the connection
  it opened, and never in `evidence` — and it is what makes the reading independent of how the
  pooler answers an anonymous startup packet. A console that cannot be read (no credentials in
  that file, a refusal, a SCRAM challenge, silence) falls back to one startup packet per declared
  pool, where `discriminates` and `control` say what those answers are worth: a control name no
  configuration declares is asked, and a refusal means the pooler resolves a pool before it
  authenticates, so each `answered` pool exists — while an answer means it authenticates first and
  answers every name, so every `answered` pool is published as `indeterminate` instead, `answered`
  is false, and past the boot window the reading is `warned`: the pooler spoke, and what it said is
  not evidence (`discriminates` is `null` when the control itself said nothing, and both are `null`
  when the console settled the question). `verified` is the single answer to whether an `answered` pool is proof: true when the
  console listed it or the control was refused, false when neither could be read, `null` while the
  control is unchecked. `judged` is whether the boot window has closed, so a surface can tell a
  reading it has not judged from one it has. The block
  also names where the packets went — `host`, `port` and `address`, read off the probe's own
  answer — because a probe aimed at the wrong port reports the same `silent` as a pooler that is
  down, and the pool names alone cannot tell an operator which of the two they have. It is the
  read-only half of the same probe the per-minute flip repairs with: on the configured host and the
  `[general] port` of the file the pooler is running on, the console's list where it can be read,
  otherwise one wave of startup packets — every declared pool and the sentinel opened at once under
  a single `timeout_ms` deadline, so a large declared set costs one timeout rather than one per
  pool — and no credential in that fallback — and nothing written. A pooler that answered nothing at all is `warned` rather than failed, so a
  probe pointed at the wrong address cannot fail a healthy installation, and like everything else
  in this list it is not judged while the boot window is still open — the flip re-applies the
  configuration inside it, and past the window nothing does. `db:doctor`'s `pool probe answer` row prints
  the same verdict and the same sentence, and nothing is asked at all unless the probe is armed
  (`enabled` and `applicable` are what say whether it was). The flip asks the same question after
  it applies a mode, which is the one state nothing else could report: the file is the variant the
  new mode asks for, `pgcat mode` finds the two files in step, and the pooler is still serving the
  mode it held a moment ago. The refusal is read back with the same bounded attempts a repair's
  starts use, because both ways of applying a config return before pgcat has re-read anything —
  and a pooler that still refuses is restarted on the file the run just wrote, in the same run, and
  the run reports `repaired` with the transition in its sentence rather than a clean `flipped`.
  Silence is not a refusal here either: a pooler that answered nothing is never restarted. This is
  also the reading the probe is *for*, so it is the one that moves with the switch:
  `swrr.pgcat.pool_probe.enabled` ships `false`, and while it is off — or when the applied variant
  declares no pool to ask about — a `flipped` verdict is the copy and the supervisor command's exit
  code rather than anything the pooler said. Which is which, place by place, is written down in
  [docs/pgcat-pool-probe.md](docs/pgcat-pool-probe.md#what-is-read-back-and-where-it-is-not).
- **What does not fail.** A window that is still open, a container with no boot stamp at all
  (`window.source: no_stamp` — a local run, or an image whose entrypoint predates the stamp), and
  an installation where pgcat does not apply. `db:pgcat-flip --status` prints the whole window as
  `flip_window` / `flip_window_state` / `flip_converged` / `flip_runs` / `pool_repairs` rows, and
  `--status --json` carries it under `status.window`, so the same facts are readable without an
  HTTP endpoint. `pool_repairs` is the sibling counter `flip_runs` cannot be: every run that found
  a running pooler refusing a pool and repaired it is counted, with the time of the last one, and
  the two together are what tells a one-off repair from a pooler that keeps needing one — a state
  `last_kind` reads as the same `repaired` however often it happens. The state file records *which*
  pool the pooler refused and *which* variant declares it, printed as `last_repair_pool` and
  `last_repair_mode` rows beside the count: the refusal is the run's sentence, and a table read a
  day later had nothing else to name the pool with. Beside them is the **ledger** — one entry per
  repair still on file, each naming when, the pool, the mode and whether the restart cleared it,
  printed as `repair_1`, `repair_2` … newest first and published as `pool_repairs.ledger`. Two
  fields can only describe the newest repair, and the question a repair rate opens is whether *any*
  of them worked: three repairs on one pool that each cleared and three that moved between pools
  with none clearing read the same on `last_repair_pool`. `db:doctor`'s `pool repairs` row reports
  the same count and time from the same reading, so a preflight and a status table cannot count one
  container's repairs differently.
- **What warns without failing.** `/health/db` publishes `pool_repairs` beside `pool_probe`: the
  repairs this container recorded inside `swrr.pgcat.pool_repairs.window_seconds`, the threshold
  `swrr.pgcat.pool_repairs.max_repairs` those are judged against, and `warned` when the first is
  past the second. The count cannot tell a container that repaired itself once at boot from a
  pooler being repaired on run after run, and the rate can — which is the fact a monitor needs and
  the one the status is deliberately not moved by, because a repair is the self-heal working and
  the blocks that fail this endpoint are the faults standing now. `judged` is false and `in_window`
  is `null` for a state file that carries a count and no times: reading that as "none recently"
  would be the comfortable answer rather than the true one. `ledger` is the repairs themselves —
  `at`, `pool`, `mode`, `cleared` per entry, oldest first — so a warning describes which pool kept
  needing the repair and whether the restarts were clearing it, rather than only how many there
  were. The shipped line is more than three
  repairs in an hour, and the decision, the retention the window buys and the shapes it rejected
  are in [docs/pool-repair-rate.md](docs/pool-repair-rate.md).

The window says nothing about `--dry-run`: a rehearsal answers what a flip *would* do, and a
container that has stopped flipping is exactly the container a deploy wants to rehearse against.

### The window block: every key it publishes

`/health/db` publishes the boot window as `flip.window`, and `db:pgcat-flip --status --json`
publishes the same array as `status.window` — one array from `PgcatConfigFlipper::windowStatus()`,
so this table is the documentation for both. The status *table* renders it as rows, `db:doctor`'s
`pool repairs` row and the endpoint's `pool_repairs` block are built from the same reading, and the
ordinary `/health/db` status is not moved by any of it except `failed`, so a reader arriving here
from a payload has one place to look rather than four.

| key | what it is |
|---|---|
| `boot_file` | the path the container's boot stamp is read from (`swrr.pgcat.boot_file`), published so a reader can name the file a wrong window came from |
| `source` | `stamped` when a boot time was read and `no_stamp` when nothing recorded one — the field that keeps *not judged* from reading as *the window passed* |
| `booted_at` | when the container booted, ISO-8601 UTC, or `null` with no stamp |
| `booted_at_unix` | the same moment as unix seconds, which is what the deadline is computed from |
| `window_seconds` | the window the settings resolved to (`swrr.pgcat.flip_window_seconds`), with a zero or negative value replaced by the default |
| `deadline` | `booted_at` plus the window, ISO-8601 UTC, or `null` with no stamp |
| `deadline_unix` | the same moment as unix seconds |
| `remaining_seconds` | how long is left, rounded to milliseconds and negative once the deadline has passed; `null` with no stamp |
| `closed` | whether the deadline has passed — false with no stamp, because there is nothing to compare against rather than time being on the container's side |
| `runs` | how many runs the state file has recorded: every run that took the flip's lock and reached a decision (`flipped`, `no_change`, `repaired`, `failed`) |
| `last_run_at` | when the last of those ran, ISO-8601 UTC, or `null` when none has |
| `last_kind` | what that run found — `flipped`, `no_change`, `repaired` or `failed`, the kinds a recorded run can reach, or `null` when none has |
| `last_refusal` | the sentence a run that left the file alone wrote — the variant it would have swapped in declares a pool with no address that resolves from this container — or `null` when the newest run acted, and when it refused nothing |
| `last_refusal_at` | when that refusal was recorded, ISO-8601 UTC, or `null` |
| `last_refusal_mode` | the mode whose variant was refused, on the same terms |
| `pool_repairs` | how many pool repairs the container has recorded over its life |
| `last_pool_repair_at` | when the last repair happened, ISO-8601 UTC, or `null` |
| `last_repair_pool` | the pool the last repair was refused for, or `null` when there was no repair and for a state file written before the name was recorded |
| `last_repair_mode` | the mode whose variant declares that pool, on the same terms |
| `last_repair_cleared` | whether the pools answered once the last repair had run — the read the flip takes after it re-applies the file, `null` for a state file written before the answer was measured |
| `pool_repair_ledger` | every repair still on file, oldest first, one entry each of `at`, `pool`, `mode` and `cleared` — the newest entry is the four keys above, and the list is what makes a repair that keeps landing on one pool legible |
| `converged` | whether the first usable mode on record was reached inside this window's bounds |
| `converged_at` | that moment, as the state file holds it, or `null` |
| `converged_mode` | the mode it reached, or `null` |
| `applied` | whether a mode was applied inside those bounds by **either** mechanism, so a boundary task's application counts and `converged` need not |
| `applied_at` | that moment, as the state file holds it, or `null` |
| `applied_mode` | the mode applied, or `null` |
| `applied_via` | which mechanism applied it — `schedule` for the per-minute entry, `window` for a reader-window task, `manual` for `db:pgcat-flip --force-mode` — or `null` for a state file written before the mechanism was recorded |
| `failed` | closed with neither a convergence nor an application inside the window — the one field here the endpoint acts on, and the one behind `flip.failed` and the `503` |
| `failed_reason` | which of the three ways it failed when `failed` is true, and `null` otherwise |

Two rules hold for the whole block. A key that was never recorded is `null` rather than absent, so
a consumer tests a value instead of the shape of the object. And the convergence keys are sticky
for the container's life: the first run that reached a usable mode is what the window is judged on,
so a later failure cannot un-work a container that did come up. A container with no flipper at all
publishes `flip.window: null`, which is the same answer `applicable: false` gives beside it.

The `applied` keys are the other half, and they are what a second mechanism made necessary: the
per-minute entry records `converged_at` and then stops acting, while the reader-window tasks go on
moving the mode through the forced path and record no run — so `converged` cannot see them, and a
pooler a boundary task is keeping in step is not a container that failed to converge. Both write
the same mode record, which is why this half answers *what the pooler is in and who put it there*
for the container's whole life, and why `failed` is the pair of the two.

One line about the shapes, because the state file is one an operator may edit by hand: `runs` is
read as an integer and the repair facts are read as strings, so a value that is neither arrives as
`0` or `null` — while `last_run_at`, `last_kind`, `converged_at` and `converged_mode` are published
as the file holds them, because each is the record of a run that happened rather than a reading
this class derives. A hand-edited value comes through as it was written, which is the line
`db:pgcat-flip --status` draws for the same fields.

### The reader-window tasks: `db:pgcat-window-flip`

The per-minute flip stops at the end of the container's boot window. That is the right bound for
*converging at boot* and the wrong one for *following the day*: a container booted at 03:00
converges to writer-only, and by the time the 10:00 window opens nothing is allowed to change its
mind any more.

The provider registers the other half — two tasks per reader window, derived from the same
`swrr.reader_windows` and `swrr.reader_days` the resolver reads, the first time the schedule is
resolved:

| task                       | fires once a minute from | applies once                                            |
|----------------------------|--------------------------|---------------------------------------------------------|
| `activate_readers:{start}`   | `start − lead`           | `readers`, once at least one replica answers            |
| `deactivate_readers:{end}`   | `end − lead`             | `writer`, once the primary answers                      |

Each is one event per boundary, named for the task and the boundary (`activate_readers:10:00`),
and each fires from `boundary − lead` to `boundary + grace` — the eight minutes of probing asked
for, and eight more past the boundary so a target that is late is asked again rather than given up
for the day. The event also carries a `when()` filter built from that same window, so a firing
outside it is refused *before a process is spawned*: seventeen firings per boundary per reader-day,
not the twenty-five a minute-and-hour cron expression otherwise matches when its range crosses an
hour. Every firing that does run runs `db:pgcat-window-flip` with its own `--mode` and `--at`, and one run
is: resolve the boundary, ask the mode's target with one `SELECT 1` on a throwaway connection, and
— only at the boundary, and only when the target answered — apply the mode through the flipper's
**forced** path. `forceMode()` has no boot window, because the boot window is a fact about starting
up rather than about the time of day, and it records no run, so a mode applied at 10:00 cannot move
the convergence verdict `/health/db` reports for the container. It does ask the pooler the second
question every applied mode asks — is the process holding the pools the new variant declares — with
the same bounded retry the scheduled flip uses, and a pooler that did not act on the signal is
restarted on the file just written and counted as a repair (`pool_repairs`), so a boundary that
would otherwise have left every read to a new pool failing reports `repaired` instead of `flipped`.

| Setting | Default | What it decides |
|---|---|---|
| `swrr.pgcat.schedule.windows.enabled` | `false` | Whether the two tasks are registered. A switch, read as one; a value that is neither resolves to off and is reported at `warning`. |
| `swrr.pgcat.schedule.windows.lead_seconds` | `480` | How far before a boundary the probing starts — the eight minutes. A negative resolves to `0`. |
| `swrr.pgcat.schedule.windows.grace_seconds` | `480` | How far past a boundary it keeps asking, so a late target is not given up for the day. A negative resolves to `0`. |
| `swrr.pgcat.schedule.windows.log_directory` | `storage_path('logs/scheduled_tasks')` | The directory one log per task is written into — a day of windows is several tasks with several boundaries, and each file holds one boundary's evidence. Created if it is missing, because a command event runs through a shell redirect and a log that cannot be opened is a command that never runs. |

**Turn `swrr.pgcat.schedule.enabled` off in the same change.** The two read the same resolver, and they
cannot both act on one boundary — the per-minute entry checks the boot window before it takes its
lock, so once a container has converged it returns `window_closed` without reading or writing a
file — so this is a choice about which mechanism owns the mode rather than a race to avoid, and the
two may be armed together: what the entry contributes is a container's first minutes, what the tasks
contribute is the mode applied at the boundary through `forceMode()`, and either one's application
writes the same mode record — the mode, the moment and the mechanism that applied it — so the
readings say who last moved the pooler rather than describing the entry, which stops acting when the
boot window closes. Keep whichever you want, and keep both if you want both: a mode change is one
record's to describe either way.
`db:doctor`'s `flip schedule` row reports which of the two answers a boundary, and warns when
neither does. A window is skipped,
and logged at `warning`,
when it cannot be expressed honestly rather than approximated: times that are not readable, an end
at or before its start, or a window shorter than `lead + grace` (the deactivation would begin
probing before the activation could have acted). That last check is also what keeps the range
writable as a cron expression — the range *is* `lead + grace`, so a window long enough to schedule
is a range shorter than a day. The lead window is written
into each event's cron expression rather than into `between()`, because `between()` evaluates
`strtotime()` in the server's own timezone while the event's timezone is `swrr.timezone` — a cron
expression is evaluated in the configured zone. It is deliberately *wider* than the lead window
when the range crosses an hour, because a cron minute field cannot hold "52 to 8 of the next
hour" — cron multiplies the hour field by the minute field, so minute 52 of hour 9 is also
matched by minute 0 of hour 9. What narrows it back is a `when()` filter registered on the event
from its own `from`/`to`, evaluated by `schedule:run` in the scheduler process: a surplus minute
never becomes a process, a probe, or a log line. The command's own `early`/`expired` verdicts are
still there for a firing that is genuinely outside its bounds — a run that drifted, or the command
invoked by hand — and it does nothing either way.

The kinds are the flip's own vocabulary with the two boundaries' additions — `kind` is one
vocabulary, so a job reading it does not have to know which half of the command produced the
verdict:

| `kind`        | what it means                                                        | exit |
|---------------|----------------------------------------------------------------------|------|
| `early`       | a firing before this task's own lead window — nothing was asked      | `0`  |
| `waiting`     | inside the lead window and before the boundary: the target was asked | `0`  |
| `flipped`     | the boundary arrived and the target answered: the mode was applied   | `0`  |
| `no_change`   | the flipper already has that mode applied, so there was nothing to do | `0`  |
| `skipped`     | another flipper instance held the lock                               | `0`  |
| `expired`     | past the boundary and its grace — the chance to act is gone          | `0`  |
| `not_my_day`  | the boundary resolves to a day that is not a reader day              | `0`  |
| `disabled`    | the tasks are off, or pgcat cannot front this driver                 | `0`  |
| `deferred`    | the boundary arrived and the target did not answer                   | `1`  |
| `refused`     | `--mode` or `--at` was refused before anything was read              | `1`  |
| `unbound`     | the container has no weighted manager, or no flipper                 | `1`  |
| `failed`      | a step the flip needs did not work                                   | `1`  |

The one row that is not a rule a reader would guess is `1` for a target that did not answer: the
task exists to change the mode and *this* run could not, which is the outcome a scheduler should be
able to see, and the next firing inside the grace asks again. `mode`, `at` and `boundary` are what
the run was for; `mode_before` is the mode the flipper had when the run started — the fact the
decision turns on, and `null` when nothing has ever applied one; `result` is the flipper's own report
of what it did; and `probe` is the target's own verdict — `target`, `available`, the counts, and one
row per host — which is `null` on a run that never asked.

```bash
php artisan db:pgcat-window-flip --mode=readers --at=10:00 --json > boundary.json
jq -e '.kind == "flipped" and .exit_code == 0' boundary.json
jq -e '.probe.available and .probe.answered >= 1' boundary.json
jq -e '.applied_mode == "readers"' boundary.json
```

### When the schedule stops: `db:scheduler-watchdog`

The boot window answers once. It closes eight minutes after a container starts, and after that the
per-minute entry is a deliberate no-op: a container that converged in its first minutes and lost
its cron line an hour later keeps serving, keeps answering `select 1`, keeps reporting the mode the
last run applied, and reads *converged* for the rest of its life. That is not a hypothetical — it is
the 85 minutes a deployment of this package spent with a dead cron line, with every field of
`/health/db` reading `ok` throughout.

So every run of the entry stamps a beat in the flip's state file — including the runs after the
window has closed, which record nothing else — and one command asks whether anything is still
stamping it. It does no work to ask: no query, no probe, no socket, no lock, no write. It reads the
file the flip already wrote and compares two numbers, so it can be asked every minute for the life
of the container:

```sh
php artisan db:scheduler-watchdog --strict   # 0 while the schedule runs, 1 when it stops
```

Beside that verdict it names the three causes a stopped schedule has that the state file cannot show
— the store the runs' overlap mutexes live in, how many entries on the built schedule run
`db:pgcat-flip`, and the boot stamp with the mode and owner it was found with. They are *readings*
rather than verdicts: they travel in the object under `causes` — here, and under `schedule.causes`
in `/health/db`, from the same class and in the same words — they never move the exit code, and an
installation whose entry is not scheduled reports none of them. Two cost nothing but memory and this
filesystem, and the store is deliberately only named, never asked — a check that runs every minute
answers from the state file, and one that opened a socket to the cache would be waiting on the store
instead of reporting the schedule. `db:doctor`'s `schedule beat` row takes that third reading, and
the name here says which run takes it.

| what the watchdog found                                                       | `kind`          | `--strict` off | `--strict` on |
|-------------------------------------------------------------------------------|-----------------|----------------|---------------|
| the per-minute entry is producing runs                                        | `running`       | `0`            | `0`           |
| the per-minute entry is not scheduled, so nothing stamps a beat               | `not_scheduled` | `0`            | `0`           |
| the container is still inside its boot window, so nothing is judged yet       | `not_judged`    | `0`            | `0`           |
| the container recorded no boot time, so the window cannot be judged          | `not_judged`    | `0`            | `0`           |
| the watch is switched off (`swrr.pgcat.schedule.stale_after_missed_runs`)     | `watch_off`     | `0`            | `1`           |
| the last run is older than the tolerance — the schedule has stopped           | `stale`         | `1`            | `1`           |
| no run has been recorded at all since the window closed                        | `stale`         | `1`            | `1`           |
| the container has no flipper, so there is no schedule to read                 | `unbound`       | `1`            | `1`           |

The last two rows are one verdict with two sentences, deliberately: a schedule that never started
and a schedule that stopped are the same fault one interval apart, and reporting the first as
"unknown" would be the silence the command exists to remove.

`--strict` exists for one row. An installation that has switched the watch off with
`swrr.pgcat.schedule.stale_after_missed_runs = 0` has made a *choice* rather than broken its
schedule, so it is warned about and exits `0` by default — exactly as `db:doctor`'s `schedule beat`
row warns about it — but without the flag the setting that makes a dead cron invisible would also
make the command that exists to notice one pass for ever, so a container healthcheck that would
rather be restarted than run unwatched passes `--strict`.

The tolerance is counted in *missed runs*, not in seconds, so it follows the cadence rather than
having to be raised by hand every time the cadence is:

| Setting | Default | What it decides |
|---|---|---|
| `swrr.pgcat.schedule.stale_after_missed_runs` | `5` | How many runs of the entry may go missing before the schedule counts as stopped — five minutes at the shipped one-minute cadence, twenty-five at `interval_minutes: 5`. A negative, or a value that is not a number, resolves to the default; `0` switches the judgement off, which is what `--strict` refuses. |

Nothing here measures anything itself. The tolerance, the three silences, the age and both sentences
come from the flipper's own `scheduleStatus()`, which is the block `/health/db` publishes under
`schedule` and the block `db:doctor`'s `schedule beat` row prints — so the endpoint, the preflight
and this command cannot describe one state three ways. `--json` writes the same run as one object,
in the envelope `db:pgcat-flip` and `db:probe-replicas` write: the verdict, the code, the beat — its
timestamp, its age and the limit it was compared with — the two settings the limit came from, and
`causes`, the readings beside the verdict, each with the key it was read under, so a `stale` can be
explained without opening a configuration file:

```bash
php artisan db:scheduler-watchdog --json > beat.json
jq -e '.kind == "running" and .exit_code == 0' beat.json
jq -e '.age_seconds < .stale_after_seconds' beat.json
jq -e '.missed_runs == 5 and .interval_minutes == 1' beat.json
jq -e '.causes | map(.key) | length == 3' beat.json
```

Two other surfaces answer the same question, and neither of them is this one. `/health/db` publishes
the block under `schedule` — the beat, the tolerance, the two settings it is made of
(`missed_runs`, `interval_minutes`) and these three readings under `causes` — and
returns `503` when the beat has stopped, for the monitor *outside* the container; `db:doctor`'s `schedule beat` row fails, and `--strict` fails a release, for the preflight
*before* one. This command is for the healthcheck *inside* the container, which has no HTTP client to
call the endpoint with and no preflight to run: `CMD php artisan db:scheduler-watchdog --strict` is
the whole of it.

### Reading the distribution: `db:replica-status`

Prints each weighted replica's host, port, CPU cores, RAM, resolved weight, share of reads, health
and failure count — then the formula in force, the pool cache size, the store backend and whether
it is healthy, pgcat's state, and the boot audit's standing findings. Nothing it *finds* moves an
exit code: it reports, and `db:doctor --strict` is the gate. The one code that is not `0` is the
guard *before* the report — a container with no weighted manager, where there is no distribution to
print — and it is `1` on both channels, so a pipeline that runs this command sees a failure exactly
when the deployment never registered the manager.

`--json` writes the same run as one object, in the envelope `db:pgcat-flip` and
`db:probe-replicas` write: the command, the verdict, the exit code, and the evidence after them.
The evidence is the manager's own `healthSummary()` under `status`, the flipper's under `pgcat`,
and the audit's block under `audit` — the last two are the same arrays `/health/db` embeds under
the same two names, so a job reading a terminal report, a saved one and the endpoint is reading
one vocabulary:

```bash
php artisan db:replica-status weighted --json > distribution.json
jq -e '.kind == "distribution" and .exit_code == 0' distribution.json
jq -e '.status.degraded == false and .status.store_healthy' distribution.json
jq -e '[.status.replicas[] | select(.healthy == false)] | length == 0' distribution.json
jq -e '.audit.available and .audit.count == 0' distribution.json
```

| `kind`         | what it means                                              | exit |
|----------------|------------------------------------------------------------|------|
| `distribution` | the weighted replicas were read                            | `0`  |
| `no_replicas`  | the connection has no weighted read replica to describe    | `0`  |
| `unbound`      | the container has no weighted manager, so nothing was read | `1`  |

Degradation is a field rather than a verdict: `status.degraded` says the primary store is down and
reads are being served from this process's own store, and the command still exits `0` — the number
is not what a deploy should branch on, the field is.

Every route is reported, including the two that found nothing to describe, and this table is bound
the same way the other commands' tables are: `DbReplicaStatusTest::test_the_matrix_agrees_with_the_readme_exit_table`
reads it and asserts that the routes a run can reach are exactly the rows written here, that every
cell of the exit matrix is an instance of one of them — each route exits the same code whether the
run renders a table or writes an object, which is why the table has one `exit` column — and the code
each one exits. The one row that exits `1` is the guard, and it is driven down both channels:
`DbReplicaStatusTest::test_the_exit_code_is_a_function_of_the_route_and_the_channel` runs every
route on the terminal and again as an object.

### Probing: `db:probe-replicas`

The exit code is what a scheduler reports, so it says whether the sweep did its
job — not whether every replica is well:

| what the sweep found                     | exit                             |
|------------------------------------------|----------------------------------|
| at least one replica answered            | `0`                              |
| the connection has no `read` list at all | `0` — nothing was asked of it    |
| no entry in `read` is a replica map      | `1` — nothing could be probed    |
| every replica failed                     | `1` — nothing was marked healthy |
| the container has no weighted manager    | `1` — there was no sweep         |

A *partial* failure stays `0`: marking a replica that is down is what the command
is for, and the health monitor — not the exit code — is that record. A sweep that
reached nothing is the different case, and the two ways that can happen are named
separately in the run's closing line, because they are repaired differently:
`Nothing could be probed: the read list on [x] holds no replica array …` is a
configuration shape (`read` must be a list of maps, or one map), while `No replica
answered: 2 probed, all failed …` is reachability.

`read` written as a single config map rather than a list of them is one replica,
which is what routing does with it. Reading it as nothing would make the command
exit `1` every thirty seconds on an installation whose single replica is serving
fine, and an exit code that is always non-zero is an exit code nobody reads.

`--json` writes the same sweep as one object, in the envelope `db:pgcat-flip` and
`db:replica-status` write — and the per-replica rows `-v` prints are its `replicas`, so `--json -v`
is one object rather than two channels. The counts are of the replicas the sweep attempted, and a
*partial* sweep is still `answered`, which is the asymmetry the exit table documents: the object
says which replica failed and why, and the code says whether the run did its job.

```bash
php artisan db:probe-replicas weighted --json > sweep.json
jq -e '.kind == "answered" and .exit_code == 0' sweep.json
jq -e '[.replicas[] | select(.healthy == false)] | length == 0' sweep.json
jq -e '.counts.probed == (.counts.answered + .counts.failed)' sweep.json
```

| `kind`            | what it means                                                    | exit |
|-------------------|------------------------------------------------------------------|------|
| `answered`        | at least one replica answered — a partial sweep is still this     | `0`  |
| `no_read_list`    | the connection has no `read` list at all                          | `0`  |
| `no_replica_maps` | no entry in `read` is a replica map, so nothing could be probed   | `1`  |
| `none_answered`   | every replica failed                                              | `1`  |
| `unbound`         | the container has no weighted manager, so there was no sweep      | `1`  |

The kinds are the cases the exit table above documents, one to one — a case that exits differently
has to be a different verdict, or `kind` would be a word a scheduler cannot branch on — and
`DbProbeReplicasCommandTest::test_every_json_kind_is_documented_with_its_exit_code` reads this
table back to assert exactly that.

Every row is pinned by
`DbProbeReplicasCommandTest::test_the_exit_code_is_a_function_of_what_the_sweep_reached`,
which probes a real connection per row and asserts the code, the sentence beside
it, and the `host:port` results that had to reach the health monitor — the half of
the command that is otherwise invisible, because the probe's own connection is
purged after every attempt. That matrix is not left to be kept in step with the
table above by hand: `DbProbeReplicasCommandTest::test_the_matrix_agrees_with_the_readme_exit_table`
reads this table out of the README and asserts each row's number against the cell the
matrix enforces, and asserts that the two name the same cases — so a documented case
cannot lose its last cell, and a cell cannot be added without documenting it.

The flipper only ever acts on a PostgreSQL connection — [Pgcat](#pgcat) has the
details.

### Preflight: `db:doctor`

`php artisan db:doctor` answers the question a deploy actually cares about — *will
this installation do what it is configured to do?* Twenty-six things can be wrong while
the application still boots and answers requests, and each one is a row.

A bare run inspects the connection the package follows — `db-manager.swrr.connection` when the
installation sets it, `database.default` otherwise, the same `ActiveConnection` rule the gate, the
flipper, `/health/db` and `db:replica-status` read. Name a connection positionally to inspect a
different one; `--config-file` judges a file rather than the installation and keeps its own `pgsql`
default.

| Row                  | Fails when                                                                                                                                         |
|----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| `boot environment`   | *warns* when the configuration is cached and the environment file this boot read was written **after** that cache was built: the rows below are then reading the cached values, so a setting the operator changed has not arrived, and the row names `php artisan config:clear` as the repair. States both facts in every state — the file the boot read (from `environmentFilePath()`, so a `loadEnvironmentFrom()` name is reported rather than a hardcoded `.env`, and an application that keeps its settings in the process environment says no file was read) and whether `configurationIsCached()` is true, with the cache it compared and the order it found. It reports what it could measure and invents no ordering a missing cache file would not support. No value is refused and nothing is dated: a boot's environment is not a finding the audit keeps. The one row here that fails a *release* rather than an image, and the reason `--strict` is worth running on a deploy |
| `provider swap`      | the framework's `DatabaseServiceProvider` is still in charge, so `db` is not the weighted manager and reads are unweighted                         |
| `weighted factory`   | `db.factory` is not `WeightedConnectionFactory` — the replica is chosen there, so weighting is not running either                                  |
| `connector`          | the class that actually builds the connection, and where that answer came from. Laravel's own `createConnector()` takes a `db.connector.<driver>` binding **before** its own map, so an application that replaces the framework's PostgreSQL connector replaces it for every connection of that driver — and on a PostgreSQL connection that class is usually load-bearing, because it is where the option path the application's own connection config is written with is added. Nothing in configuration shows that, so the row names the class and says whether it is the framework's own or the installation's, naming the binding that answered when it is one. The other half of what builds a connection is the class the framework constructs around the PDO, and that has its own replacement point: `Connection::resolverFor($driver, …)` is a global registry `createConnection()` consults **before** its own map, invisible to the connector and to configuration both. So the row also builds the connection `ActiveConnection` follows — from its config with the read list removed, because the class does not depend on the replica choice and asking the factory for the read/write pair would read the store — and names the class it resolves to, saying whether an installation's resolver is registered and whether the connection in use was built through it. That second half is the state nothing else can show: a resolver registered after the application built its connection leaves the application on the framework's class, and a row reading the registry alone would report the replacement as in place. **Passes** in every state that is not a fault, deliberately: a replaced connector and a replaced connection class are the framework's own extension points and the ordinary way an application adds to it. **Fails** when nothing can be built at all — the connection `ActiveConnection` follows is not declared (the framework's own `A driver must be specified.`) or declares a driver no connector is registered for (`Unsupported driver [x].`), which is a mistyped name or driver and is reported by no other row, since the gate only asks what pgcat can front and only while it is armed. It fails as well when the connector exists but the connection's own build throws — a config the framework cannot turn into a connection object is one the installation cannot use — carrying the framework's sentence for it. Where `db.factory` cannot be asked at all — resolving it threw, or it resolved to something that is not a `ConnectionFactory` — the row passes and says the reading was not taken, leaving that binding to `weighted factory`: one cause reported twice reads as two problems. Prints no `suggestion`, because the repair is a binding rather than a config line |
| `published config`   | *warns* when `config/db-manager.php` is missing (the package sample is in use) or still byte-identical to the sample (nobody has reviewed a value). *Warns* as well when the file's own `generation` — the key set it was published as — is behind this package's, or is a value that is not a whole number, or is absent because the file predates the key, or is *ahead* of it, and passes when the copy's keys are current, whatever the installer put in them. A copy that is missing, or still byte-identical to the sample, is answered before the generation is read: a fresh install gets the sample-in-use warning rather than a second verdict about a key set nobody wrote, and the comparison only ever judges a file the installation has written itself. The policy is the file's own, `Support\ConfigSchema`, and the three cases are in [docs/config-generations.md](docs/config-generations.md) |
| `pgcat gate`         | `swrr.pgcat.enabled` is on where pgcat cannot act, or armed while a path a flip needs is unset. Reads the boot record as well as this boot's verdict, so it also fails with the age of a mismatch an earlier boot recorded, and warns when one is on record for a connection this run does not inspect. Prints `swrr.pgcat.enabled = false` as a `suggestion` for the switch armed where pgcat cannot act, and nothing for the other two failures: the paths it names are this installation's to choose |
| `pgcat files`        | the flipper is armed and a file a flip needs is missing, unreadable or unwritable — including the target's directory, where the atomic swap writes `{target}.tmp.{pid}`, and the state/lock directory. Names **every** problem it finds, one sentence each and each dated from its own finding, and prints a `suggestion` per problem where the package can state the repair exactly: `chmod +r` for a source it cannot read, `chmod +w` for a file it cannot write and `chmod +wx` for a directory (a rename has to traverse it), and — for an *empty* `config_path`/`state_file`/`lock_file` — the setting line with the value the published config ships. A path that is not there, and an empty `readers_path`/`no_readers_path`, get no line: those values are this installation's to choose, and a plausible-looking path pasted into configuration replaces the operator's intent with this tool's. It judges the paths a flip *cycle* writes as well as the ones a flip step names - the `.lock` companion the audit record is locked on (two boots can write one record at once) - and it judges the boot stamp `swrr.pgcat.boot_file` points at as a *read* input: `missing`, `unreadable`, `empty` or `unparseable`, each its own warning, while a readable stamp is valid whether or not the application may write it. Every sentence carries the mode and owner the path was found with, because "cannot be read" is one question away from "by whom". The record *file* itself is the `store probe` row's reading rather than a second one here |
| `write paths`        | every path this package must be able to write while the flipper is armed, in one row: the flip target and the directory the atomic swap writes its `{target}.tmp.{pid}` in, the two variants a deployment renders, the state and lock a flip records itself in, and the audit record with its `.lock` companion. Each entry names the path whose mode decides the write — the file when it is there, the directory that will have to take it when it is not — the mode and owner it was found with, and, for one that cannot be written, what that costs: a flip that cannot get its copy into place, a probe skipped because its throttle cannot be written, or two boots merging one record. **Fails** naming every path that cannot be written, with the writable ones still listed beside it; passes listing the set it judged; and names nothing while the flipper is not armed, because nothing writes then. Prints no `suggestion`: `pgcat files` owns the `chmod` lines and the findings they are dated from |
| `variant shape`      | the file a flip would swap *in* is one this installation cannot serve — the row about the **content** of the three configured variants rather than about their paths, and the preflight half of the step `db:pgcat-flip --dry-run` performs before it reports a swap. **Fails** when a variant declares a `[pools…]` section no pool name can be read out of (a truncated template, a `[pools]` with no pool below it — the reader that picks up more or less than the bare name is the failure the boot's own prune test writes a case for); when a readable variant declares no pool the pinned connection writes through, which is a write with no pool to reach; when the readers variant declares none of the pools that connection's `read` list weights, so a read chosen for one lands on a pool the file does not hold; when the writer-only variant still declares one of them, which is the readers that file exists to leave out; or when the file in place is a mixture of the two shapes — all of the read pools or none of them, and half of them is what a pool commented out of a rendered variant leaves. The pools are read off the `[pools.<name>]` section headers by the same reader the pool probe uses, and the connection's names off its own `database` and its read entries' — and a name **no** configured variant declares is deliberately not judged, because Laravel's `database` is a database name on every connection and a pool name only where a pooler is in front, so failing that would fail the configuration that works. A path this reading cannot read is skipped rather than reported (`pgcat files` owns it, and the flip's own `read source` step fails on the source a run is about to swap), and the summary counts the files it did read. *Warns* when a pool a variant declares has no address that resolves from here, naming the pool and the addresses: the container's boot prunes a pool it cannot resolve, because pgcat validates every server when it starts, so a flip to that file puts the failure the prune exists for back — and it warns rather than fails because resolution is a fact about the host that asks, where a build container, a runner or a release engineer's laptop is not the network the pooler will start in. Reads the files and the configuration and asks the running pooler nothing, so it is answered in a `--connection-only` run, and passes without judging when the flipper is not armed. Prints no `suggestion`: the repair is a pool name, a renderer or a resolver, and none of them is a value this line can name |
| `pgcat supervisor`   | the flipper is armed and the command it runs *after* the swap cannot work: its executable does not resolve for this user (not an absolute path, not on `PATH`), the program name is an unquoted glob the shell may rewrite, supervisorctl cannot answer, or supervisor does not know the program. The ways it cannot answer are told apart rather than reported as one `did not answer in time`: `proc_open` is not available to this PHP at all, so no command can be spawned and the sentence names `disable_functions` and the line to change (`FAIL`, and the case an image build is supposed to catch — a container with it disabled passes every other gate and cannot flip); the shell cannot find the binary on `PATH` (exit `127`); the control socket is missing, refused, or one the schedule's user may not open, and the sentence names the socket and the `chmod=0760` with `chown=root:www-data` that let the application's group reach it — the state a live task was measured in, where a `root:root` mode-`0700` socket made every flip refuse *before* it could swap a file, so a pool the pooler could not serve was never repaired; or the command genuinely exceeded the step's timeout of a few seconds. Read-only: the flip's own command with `status` in the verb position, plus — only when supervisor does not know the program, the one fault whose repair is a name — the bare `supervisorctl status` that lists what supervisord is running, whose nearest names the row then reports. Prints the setting line to paste as a `suggestion` for the two faults that reduce to a command — an unquoted program name, and a command left empty — and nothing for the rest, which are repaired in a `PATH`, a running supervisord, the socket's own mode in `[unix_http_server]`, or a `[program:]` section; an unknown program is named in the row's sentence rather than printed as a line, because a near miss is a ranked answer and a `suggestion` is a value a gate may apply without reading it |
| `replica metadata`   | *fails* when a replica's `weight`/`cpu_cores`/`ram_gb` is a value the resolver does not read as written — not a number, or a number under the floor that key is read at — naming the replica and what the resolver reads instead. A weight it cannot read is read as `0`, and `0` is how a replica is disabled, so that replica leaves the pool: without this the row reports the smaller pool as the installation. Also names a replica disabled with `weight: 0`, which is a choice and does not fail. The pool's own arithmetic comes from the resolver rather than from this row: `replicaStatus()` is the pool, `poolExclusions()` is what it does not hold and why, and the two partition the read list. *Warns* when the replicas carry no metadata at all, so the resolver picks at random while the table still looks weighted |
| `read caps`          | *warns* when a read endpoint's own `statement_timeout` is far below the writer's — less than half of it — because a read this package routes there is then cut where the writer was configured not to cut it, so a statement the writer would have finished is cancelled instead. Asks each endpoint of the connection's `read` list **and** the writer — one query per endpoint, on a throwaway connection — and only while `swrr.read_path.enabled` (`SWRR_READ_PATH_ENABLED`) arms it: it is one connection per endpoint, so with the probe off the row says so rather than reporting silence as if the endpoints had been asked. Reports unequal caps as the fact they usually are — the pair [docs/read-path-cancellations.md](docs/read-path-cancellations.md) was measured on is 90 s against 120 s, and the whole reason a read a replica cut can be answered by the writer is that the caps differ — and never fails or warns over an endpoint that refused, timed out or answered without the setting: that endpoint is named with what it said, because reachability is the health monitor's question rather than this row's. Prints no `suggestion`: a parameter group's cap is not a value this line can write |
| `standby feedback`   | *warns* when a standby in the connection's `read` list is in recovery with `hot_standby_feedback` off: it does not ask the primary to hold the row versions a query's snapshot needs, so a read chosen for it can be cancelled by a conflict with recovery — SQLSTATE 40001 — at any moment, and the caller is the one that has to answer it. Read by the same sweep as `read caps` and armed by the same switch, and it passes in each of the other shapes: every standby keeping it on, a read endpoint that is not in recovery at all (reads chosen for it reach a primary, where nothing is cancelled by a conflict with recovery), and an endpoint that did not answer, which is named with what it said. Prints no `suggestion`, for the reason `read caps` prints none |
| `read/write pair`    | the reading of the three that asks nothing — it is read from the connection's configuration, so it is answered whatever `swrr.read_path.enabled` says — and it states what a statement pinned to the write connection reaches: the connection declares a `read` list **and** a `write` block, so reads are pooled and a pinned statement is answered by the writer; one of the two, so a pin reaches the connection's own host instead of the pooled reads, or reaches the server every read already uses; or neither, in which case one host answers everything and a pin has nothing to escape. Laravel honours `useWritePdo()` only where the two halves are distinct, which is why the shape is worth stating — and it is a **reading** rather than a verdict: a single-host connection is a documented installation, and whether an application pins reads is that application's own setting, so this row passes in every state it can find |
| `switch values`      | **Fails** when `swrr.pgcat.enabled`, `swrr.pgcat.use_reload` or `swrr.allow_local_fallback` is written as something that is not on or off — `'false'`, `'off'` and `'no'` are how off is written, and a cast reads every one of them as *on*, which on the pgcat switch arms the file swap. The row quotes the value, quotes the accepted spellings, and names the value the setting falls back to. Names **every** switch it refuses rather than the first, and dates each from its own finding in the boot record. Nothing is suggested: re-spelling `'flase'` would be guessing at what was meant |
| `reader windows`     | `swrr.reader_windows` holds an entry that is not a window — the flat `'10:00-14:20'` is the one everyone writes first — or is not a list of windows at all, or `swrr.reader_days` is not a list of day numbers — `'1,2,3'` written as one string is the same mistake one key over. **Fails** on both, naming the entry and quoting the shape the setting reads: reading a typo as "nothing" is what inverts the setting, so the package refuses it instead. *Warns* on the three ways a well-formed setting still cannot act — an empty day list (permissive), days outside 1…7 (the pool is never used), and windows whose start is not before their end (never entered). When the refused value names its own replacement — the flat string, `'1,2,3'` — the row also prints the setting line to paste as a `suggestion` under it. Names **every** problem it finds rather than the first, and dates each from its own finding in the boot record |
| `pgcat mode`         | **Fails** when the pooler is on the configuration the reader windows are not asking for, and leads with which way round it is: the writer-only config while a reader window is open, so every read the resolver meant for the replica pool reaches the writer, or the readers config outside every window, so reads keep reaching a replica through the hours the fallback holds them on the writer. Reads pgcat's own *file* rather than the mode the last flip recorded, so a task that booted outside a window, converged to the writer-only config and never flipped again still shows here — that shape is the incident the row exists for. Prints the flipper's own sentence rather than a second copy of it, the same one `/health/db` reports and logs, which names the file in place and the command that moves it; so no `suggestion`, and the verdict is dated from the boot window like the endpoint's. Passes when the flipper is not armed — no file is compared, so the two cannot disagree — and when the file could not be read at all, which is reported as *nothing compared* rather than as a pass, because judging a file is `pgcat files`' row |
| `pool probe armed`   | nothing can ask the running pooler about its pools: `swrr.pgcat.pool_probe.enabled` is off, or the file the pooler is running on names no dialable `[general] port` — the pooler is then taken at supervisord's word, which cannot tell a pool it is not serving from one it is. Configuration only: the switch and one file, no socket, which is why a build container can answer it and `--connection-only` keeps it. Passes in every state that is not a missing prerequisite — an inert flipper, a probe that is off, and a variant that declares no pool each say which of the three they are — because none of them is a fault, and the pool names it is armed for are printed here so the preflight says what will be asked without asking |
| `pool probe answer`  | the running pooler is not answerable for a pool the configuration declares: pgcat is RUNNING — `pgcat supervisor` says so — and holds no pool for a database the application is connected to, so every read to it fails with `No pool configured for database: …`. The reading is the pooler's own inventory where it can be read: `SHOW POOLS` on pgcat's admin console, on the configured host and the `[general] port` the file the pooler is running on names, with that file's `[general] admin_username` and `admin_password` — one connection for the sweep, no `psql`, no connection through the pool, and a declared pool the list does not carry **fails** the row exactly as a front-door refusal does. That is what makes the row independent of how the pooler answers an anonymous startup packet, which is a property of its ordering rather than of its pools. A console that cannot be read — no admin credentials in that file, a refusal, a SCRAM challenge, silence — falls back to one wave of PostgreSQL v3 startup packets — every declared pool asked at once under a single timeout — and the first message back from each, with no credentials: a pooler that resolves a pool before it authenticates refuses a name it holds no pool for, and a pool that exists behind a database that is down still answers, because the question is what the pooler *has* rather than what it can reach. Whether those fallback answers are *proof* is settled by one more name, a control no configuration declares: refused, the pooler reads pools before it authenticates and each answer proves the pool exists; answered, the pooler authenticates *first* — which is what the deployment this was written against was measured doing — and answers every name, so the row *warns* once the boot window has closed rather than passing: a green row is a claim that the pooler is answerable for its pools, and this is the one reading that could not make it. *Warns* for a pooler that answered nothing at all — refused, timed out, or silent — rather than failing it: a probe pointed at the wrong address must not be able to fail a healthy installation, and the same line is what keeps it from restarting a healthy pooler every minute. Every row that asked something ends with the endpoint the packets went to — `— probed tcp://host:port`, read off the probe's own answer rather than off the settings — because a probe aimed at the wrong port reports the same silence as a pooler that is down, and the pool names alone leave an operator nothing to check. Says `not asked` and passes when the row above found nothing to ask, because a gate that selects this row by name must still find it, and it is *not judged* while the boot window is still open, where the flip still re-applies the configuration. Prints no `suggestion`: the repair is a restart of the pooler or a file a flip applies, rather than a value this line could name |
| `pool repairs`       | how many pool repairs this container has recorded, and when the last one happened. A repair is the self-heal working rather than a fault — a run that found the running pooler refusing a pool the applied file declares re-applied the file, and the fact that it did is the answer the self-heal gave — so the row **passes** in every state it can find and states the count and the time, the line `read/write pair` draws for its own reading: failing on it would fail an installation for the flip having done its job. What it adds is the difference `last_kind` cannot carry — two repairs a minute apart and two a week apart both leave the last run reading `repaired` — and the standing fault, when there is one now, is `pool probe answer`'s row, which asks the pooler rather than reading its history. The two facts are `PgcatConfigFlipper::poolRepairStatus()`'s, the same derivation `db:pgcat-flip --status` prints its `pool_repairs` row from, so the two surfaces cannot count one container's repairs differently; a repair is only possible inside the boot window, because a run past it returns before it takes the lock, and the row says so rather than letting a count that is not moving read as a pooler that has stopped needing repair. Read from the flip's state file and nothing else, so it is answered in a `--connection-only` run. Prints no `suggestion`: the repair for a pooler that keeps refusing pools is the pooler — a restart, a file, an address — and none of them is a value this line could name |
| `flip schedule`      | nothing moves the pooler at the boundaries the configuration is written for. *Warns* when the reader-window tasks are on and no boundary is scheduled — every window is unusable, or too short to hold `lead_seconds` + `grace_seconds` — and when the flipper is armed with neither the per-minute entry nor the window tasks on, which leaves pgcat's file where the last write put it while the resolver's mode moves on. **Fails** on either `swrr.pgcat.schedule.enabled` or `swrr.pgcat.schedule.windows.enabled` written as something that is not on or off — the two switches `switch values` does not cover — naming the value, the accepted spellings and the value the setting falls back to, which for these two is *on* for the cadence and *off* for the tasks, each the value its setting documents. On a run that reads cleanly it says which mechanism answers a boundary: the reader-window tasks, named with their boundaries and their lead and grace, or the per-minute entry alone, which converges the pool in the first minutes after a container starts and is then a no-op. **Both** armed is a pass rather than a warning, and says so: one mechanism converges a container in its first minutes and stops at the end of the boot window, the other follows the day for as long as the container lives, no boundary is contended — the entry checks the boot window before it takes its lock, so once a container has converged it returns `window_closed` without reading or writing a file — and the two share the record that used to be the argument against the pair: either one's application writes the mode, the moment and the mechanism that applied it, so `pgcat mode` and `/health/db` say which mechanism last moved the pooler instead of describing the one that has stopped acting. The row prints no `suggestion`, because the repair for either warning is a choice between two settings |
| `schedule beat`      | the per-minute entry has stopped producing runs. The row above reads what is *configured* to move the pooler; this one reads whether that mechanism has been *running*, which is a different failure at a different moment — the entry can be registered, listed by `schedule:list` and armed exactly as documented while the cron line (or `schedule:work`) that fires it is gone, and every other reading then describes a world that stopped moving. **Fails** when the last beat is older than `swrr.pgcat.schedule.stale_after_missed_runs` cadences — five minutes at the shipped one-minute interval — and when no beat at all has been recorded since the boot window closed, which is the same fault one interval earlier. *Warns* when the watch is switched off (`stale_after_missed_runs = 0`), and `--strict` fails a release on that: an installation that has switched off the only check that notices a dead cron is a fact a preflight puts in front of somebody. *Not judged*, in the row's own words, when the entry is not scheduled, while the container is still inside its boot window, and when it recorded no boot time at all — "nothing is watched" and "watched, and it is well" must not be the same silence. Beside that verdict the row names the three causes a stopped schedule has that the state file cannot show — the store the runs' mutexes live in and whether it answered, how many entries run `db:pgcat-flip`, and the boot stamp with the mode and owner it was found with — as *readings* rather than verdicts, so the row's status and the exit code stay the beat's and an installation whose entry is not scheduled is told none of them; a bounded run (`--connection-only`) names the store without asking it, because being answerable where the store is not there is what that mode is for. Prints no `suggestion`: the repair is the container's cron or `schedule:work`, and the row's sentence names it |
| `store probe`        | *warns* when the store check can never run: probing switched off (`swrr.audit.store_probe_seconds = 0`), or an in-process primary store with nothing to reach. **Fails** when the audit record cannot be written — the record is what throttles the probe, so without it the `PING` is skipped on every boot and an unreachable store goes unreported. Names **every** state it finds rather than the first: an installation that is both switched off and unable to write the record is told both, and the row's verdict is the loudest of them. The two states are boot findings of their own (`swrr.audit.store_probe_seconds.off` and `swrr.audit.file.unwritable`), so each is dated from its own record entry — a record a mode left read-only is repaired before this row is asked, so its date lands, and a file this account genuinely cannot change carries its findings beside the record, so that date lands too |
| `probe stamp`        | the audit record is not being written at all: the probe stamp in it is older than the runs that should move it, so nothing has run the boot audit where the record lives. The row above asks whether a probe *could* run; this one asks whether one has, and it is the only reading here that tells a record nothing writes from a quiet one — a schedule that stopped, or runs writing a state directory this installation does not read, leaves every other row describing an installation that no longer exists. The age is the one **before this run's own boot wrote anything**, because that boot sends the probe whenever the stamp is due and would otherwise clear the fault it is reporting; a run that never booted reads the record instead. **Fails** past five missed cadences — five minutes at the shipped probe interval and one-minute entry, five hours on an installation that probes hourly — where a cadence is the longer of `swrr.audit.store_probe_seconds` and `swrr.pgcat.schedule.interval_minutes`, the same five misses `stale_after_missed_runs` ships for the beat. **Passes**, saying which state it is not judging, when probing is switched off, when the record cannot be written, when the store is in-process, when the flip schedule is not armed (no run is guaranteed, and a web installation is written at whatever pace its traffic has), and when the record holds no stamp at all — a fresh installation rather than a stale one. Prints no `suggestion`: the repair is a cron, a `schedule:work` or a mounted state directory, and none of them is a value this line could name. Neither a finding nor dated: the state it reports is the absence of writes to the record that would carry a date |
| `store reachability` | the primary store cannot serve a read: no usable `redis` binding, or a connection that refuses — workers then fall back to an in-process rotation that is not shared between them |
| `real query`         | the connection this run follows could not answer one real query — `select 1`, the same statement `/health/db` runs — and the row is also how a run says it never asked. A query is the one reading here that leaves the process, so it is put to a database only where `--real-test` asks for it: without the flag the row **passes** saying nothing was connected to, which is what keeps `--connection-only`'s promise of a run with no reachable database, and it is a row rather than an omission so a gate selecting it by name can never take its absence for a pass. With the flag the connection is the one `ActiveConnection` resolves (`db-manager.swrr.connection`, else `database.default`), asked through `DB::connection()` — the application's own path, so a read/write connection goes through the weighted factory exactly as a request would. **Fails** when the driver refused, carrying the driver's own words — the sentence an operator pastes into a search, and for PostgreSQL the one with the SQLSTATE a deploy gate matches on — and when no connection is named at all, where there is no database to ask. **Passes** naming the connection and the milliseconds it took, which is the proof a deploy gate promotes an image on: no other row opens a connection, so an installation can read exactly as documented while nothing behind it answers. Prints no `suggestion`: the repair is a pooler, a host or a credential, and none of them is a value this line can name. The endpoint's own `swrr.health.pinned_query` switch is not consulted — it turns the *endpoint's* query off where the question is not worth asking, and a flag a gate passed on purpose is that gate's to ask |

Read-only, so it is safe in a deploy pipeline: nothing is written, no replica is
queried and no flip is attempted. Two checks reach outside the process: the store
check, which is a real `PING` on `swrr.redis_connection` rather than a look at the
store's own health
flag — that flag is only lowered *after* an operation has already failed, so on a
fresh process it says "nothing has gone wrong yet", which is not "the store is
reachable". An unreachable store therefore costs one connect timeout.

The pgcat file check is the other one that has to look past the configuration: the
gate only asks whether the three paths are *set*, so an installation can be armed,
gated correctly and still be unable to flip. The check reads the paths off the
flipper's own status, so it judges the files a flip really touches — the reader
source and writer source must be readable (swap() picks one by mode), the target
must exist and be writable, and the target's directory must accept the temp file the
atomic swap writes. The `state_file` and `lock_file` directories are included because
both writes are silenced with `@`: if they fail, a flip still reports success and
then restarts pgcat again on the next poll, forever. Every unusable file is named in
the row. Readability and writability come from `is_readable`/`is_writable`, so no
probe file is ever created.

The files a run leaves behind are handed back writable, because the run that writes one
is routinely not the account that writes it next: the per-minute entry and a `db:pgcat-flip`
an operator ran from a shell are the ordinary pair, and a state file or lock created under
one of their umasks is a file the other cannot open for writing at all. `Support\WritableFile`
is the one helper: a flip leaves its state file and its `.lock` at `0666`, and the boot audit
leaves its record and the `.lock` it is held on the same way — handed back when the lock is
opened, so a process killed while holding it still leaves the file usable. A file another account
left read-only is repaired before the open or the write, so the run that meets it still locks and
still records rather than skipping both under a `@`. Nothing is created by the hand-back, and a
filesystem that refuses the mode is not turned into a failed write: the next process reports the
state it meets.

Exit `0` when nothing failed, `1` when a check failed — or, with `--strict`, when any
check warned:

| the rows | `--strict` off | `--strict` on |
|---|---|---|
| no failures and no warnings | `0` | `0` |
| warnings, no failures | `0` | `1` |
| any failure | `1` | `1` |

`--strict` moves the exit code and the closing line, and nothing else — the rows are the
same either way — so `php artisan db:doctor --strict` is a release gate. That line is what
an operator reads *beside* the code, so a warning the flag turned into a failure says so,
and names the flag that did it: exit `1` with nothing failed is otherwise undiagnosable
from rows that are all `PASS` and `WARN`. A pipeline reads the same three facts as fields —
`exit_code`, `verdict` and `strict` — from `--json`, a few paragraphs below.

```
$ php artisan db:doctor --strict
…
11 checks: 10 passed, 1 warning, 0 failed
No failures — but --strict counts the 1 warning above as failures: this run exits 1 as a release gate, not because the installation is broken.
```

The table above is read back out of the README by
`DbDoctorTest::test_the_matrix_agrees_with_the_readme_exit_table`, which asserts every cell
of the matrix against the number the table names for its case — the documented rule and the
enforced rule cannot drift apart in either direction. What the cells *do* is pinned by
`DbDoctorTest::test_the_exit_code_is_a_function_of_the_rows_and_the_strict_flag`, which
builds each row shape from real misconfiguration and asserts the counts it printed, the
code it exited with, and the sentence it closed on — including that a run *without* the
flag does not blame it. Both come from one rule, `gateFailed()`, so the sentence cannot
describe a different rule from the one that produced the code:

```
$ php artisan db:doctor
Connection inspected: pgsql, followed connection is pgsql - no connection was named, so the
package's followed connection was inspected

PASS  provider swap       WeightedDatabaseServiceProvider is in charge, weighted manager bound
PASS  weighted factory    db.factory is Uak35\WeightedDbManager\Database\Weighted\WeightedConnectionFactory
PASS  published config    config/db-manager.php is published, differs from the sample, and declares
                          the current key set (generation = 1)
FAIL  pgcat gate          swrr.pgcat.enabled is true but pgcat will never act: connection "sqlite"
                          uses driver "sqlite", and pgcat only fronts PostgreSQL. ... — recorded
                          unresolved since 2026-09-20T08:15:00+00:00
      suggestion          swrr.pgcat.enabled = false
PASS  pgcat files         flipper is not armed — no pgcat file is read or written
PASS  pgcat supervisor    flipper is not armed — no supervisor command is ever run
WARN  replica metadata    no read replicas on [pgsql] — every read uses the writer
PASS  switch values       swrr.pgcat.enabled on, swrr.pgcat.use_reload on,
                          swrr.allow_local_fallback on — each reads as on or off, so nothing
                          is refused
FAIL  reader windows      reader_windows[0] is "10:00-14:20" — each window must be an
                          array like ['start' => '10:00:00', 'end' => '14:20:00'] — a string
                          such as '10:00-14:20' is not a window. Refused: nothing is left
                          to apply, so reads use the replica pool at every hour
      suggestion          swrr.reader_windows = [['start' => '10:00:00', 'end' => '14:20:00']]
PASS  store probe         at most one PING every 60 seconds, throttled by the record at
                          /tmp/swrr-audit.json, which is writable
FAIL  store reachability  [redis(default)] could not serve a read: A connection attempt failed ...
                          [tcp://10.0.0.7:6379] — reads fall back to an in-process rotation that is
                          not shared between workers

11 checks: 7 passed, 1 warning, 3 failed
This installation will not behave as configured.
```

A `FAIL` on `store reachability` is the one worth reading twice: the application
still serves reads (they fall back), so nothing else looks wrong — but replica
choice stops being shared between workers, and the `WARN` form means this process
already fell back, which may predate the deploy. The row names which of the two
ways the store is unusable, because they are repaired differently: a connection
that refuses is Redis' problem, while `the container has no "redis" binding yet`
means the application never registered a Redis provider.

`store probe` exists because the reachability check can be silently unable to run,
and a skipped check looks exactly like a passing one. The probe is throttled by the
audit record, so an installation that cannot write that record — or that switched
probing off with `store_probe_seconds = 0` — never issues a `PING` at all: no store
finding is produced, none is resolved, and the boot audit has nothing to say. The row
reports the interval, the record, and whether the record is writable, so an
installation that can never check its store is visible rather than merely quiet; the
reachability row's `PASS` in that state means "this boot did not check", which is why
this one sits directly above it. Disabling the probe is a choice, so that is a
warning; a record this account cannot write is not, because nothing then performs the
check. One the mode alone makes read-only is the row's ordinary fault rather than a
permanent one: the boot repairs it before asking, so the row fails only when the
filesystem refuses the repair and the write.

Both states are boot findings as well, under a key each —
`swrr.audit.store_probe_seconds.off` and `swrr.audit.file.unwritable` — so the row dates each
from its own and a preflight can say how long the installation has been unable to check its
store rather than only that it is. A record another account left read-only is repaired by the
boot that finds it, before the probe is decided, so the PING runs, the finding is written and
the next boot reads it back already resolved: the record is the probe's throttle as well as
the findings' home. When this account may not change the file — another owner, an ACL — the boot
writes the record it *would* have written beside it, as a `.carry.json` next to the record. The
probe is still skipped, because the record really is its throttle, and the finding is no longer
lost: the row dates it from the carry, and the boot that finds the file writable again writes the
carry into the record and retires it — logging the resolution for a setting repaired in between,
which the record alone could never have closed. A probe that is switched on with an
in-process store is named by the row and is not a finding, because there is nothing it could have
been checking.

`pgcat gate` is the row that is not only this process's opinion. The boot audit
records a mismatch while it stands and clears it on the boot that finds the gate
open, so the row reports both halves: the verdict it computes now, and
`recorded unresolved since …` — the first sighting, preserved across boots — which
is what separates "this deploy is configured wrong" from "production has been in
this state since 2026-09-20". When the record names a connection this run does not
inspect, the row warns instead of passing silently, and `--strict` fails it.

`replica metadata` is the row whose question is easiest to get wrong. It is not "does
this installation look weighted" — a replica with `'weight' => 'heavy'` looks weighted
and is not — but "is the pool the read list describes". The pool is what the resolver
*kept*, and the resolver reads each setting at a floor declared once —
`ReplicaMetadata::WEIGHT_FLOOR`, `CORES_FLOOR` and `RAM_FLOOR`, the arguments its own
`max()` reads — so a value that is not a number is read as the floor for its key, and for
a weight that floor is 0, which is exactly how a replica is switched off. An installation
whose weight was a typo therefore lost that replica from the pool without a word, and the
row used to report the pool that was left: a count short by one, with nothing to say which
replica went or why. It now reads the *configured* replicas and fails, naming each one and
the value:

```
FAIL  replica metadata    replica metadata the resolver cannot read on [pgsql]:
                          [10.1.0.2:5432] weight is "heavy", which the resolver reads as 0
                          — a replica weighted 0 leaves the pool, so reads are routed over a
                          smaller pool than the read list describes and nothing else reports
                          that it happened
```

A cores or memory value is the same failure one key over, with the difference stated: the
replica **stays** in the pool, weighted as something other than the read list says,
because the resolver substitutes rather than drops it (`cpu_cores` becomes one core,
`ram_gb` none). The nearest case the rule has to get exactly right is `weight: 0` itself,
which *is* the documented disable: that replica is meant to be absent, so the row passes —
and names it, because a pool reported as "1 replica, total weight 10" on an installation
with two is the same quiet shrink through the front door. That name is in every branch and
not only the passing one, because the other two are about *values*: a refusal returns
before the pool is described at all, so a `weight: 0` beside one used to be a replica
nothing said was gone until the deploy after the repair, and a pool in which every replica
is disabled is reported as the replicas somebody switched off rather than as a fact about
the pool. The rule is the resolver's own
arithmetic rather than a restatement of it — its floors included, since the row reads them
from the same three constants the resolver clamps at, so a boundary that moved fails a test
rather than a routing decision — which is what makes a negative weight, a `weight: 0.5`
that truncates to 0, and a `weight: null` all reportable;
`docs/replica-metadata-refusal.md` records which values are refused, which are named, and
why `weight: true` is left alone.

The same value is refused **at boot**, which is the half that was missing: the row answers
when somebody runs a preflight, while the replicas are read when the process reads its
configuration, usually long before anyone looks. Every boot reads the configured metadata
through the same rule the row does — one class, so a log line and a preflight cannot describe
the same value two ways — and a value the resolver does not read as written is logged at
`error` level, remembered, and reported with the other findings under one key per setting:
`database.read.weight.refused`, `database.read.cpu_cores.refused` and
`database.read.ram_gb.refused`. One key each, because the three read differently and cost
differently — the weight is the one that removes a replica from the pool, and its sentence
says so, while a core count and a memory figure leave the replica there, sized as something
the read list does not describe. The keys are the setting's own path
(`database.connections.*.read.*.weight`) rather than one of the `swrr.*` names, because the
read list belongs to the connection and that is what an operator greps for; which connection
the package followed is in the finding's context. Nothing is repaired and nothing throws —
the value is still read exactly the way the resolver reads it — so an installation with a
typo boots and serves, and what has changed is that the shrink is no longer silent:
`/health/db` reports `severity: "error"` for it, and the finding closes out on the boot that
reads a readable value, whether it was fixed, dropped from the read list, or removed with the
whole list.

What the refusal *costs* the pool is no longer predicted by anything. The resolver is the thing
that builds it, so it reports the replicas it did not use and the reason for each —
`resolveWithExclusions()`, whose `pool` and `excluded` partition the read list — and
`poolExclusions()` is the manager's read of it: the other half of `replicaStatus()`, deliberately
without a health filter, because which replicas are out of rotation *right now* is the health
monitor's to report per replica. So the row can say which replica left and why instead of
comparing lengths, and the read path's own warning on an empty pool names the replicas it was
about rather than saying "all replicas" into a log with no other evidence in it. The three
reasons are `refused` (a weight the package will not read), `disabled` (`weight: 0`, which the
read list means) and `filtered` (the caller's health filter, for that call only). That decision
is in [docs/pool-exclusions.md](docs/pool-exclusions.md).

`reader windows` answers a configuration typo rather than a configuration gap. An entry
that is not an array — the flat `'10:00-14:20'` — used to be dropped in silence, which
reads as *no window at all*: the resolver is then permissive, so every read uses the
replica pool, the opposite of the fallback the setting describes, and nothing said so.
The row fails on it, names the entry (`reader_windows[0] is "10:00-14:20"`) and quotes
the shape a window has, then says what the resolver does next. Well-formed entries beside
a refused one still apply, so a typo costs the entry rather than the whole fallback. The
three remaining ways the setting can fail to act stay warnings, matching the boot audit,
because those are understood values that can do nothing — `--strict` fails them all the
same.

The same row answers the days setting, because it is the same mistake one key over:
`swrr.reader_days = '1,2,3'` is a list written as one string, and it used to be dropped
entry by entry until no day was left — which makes the resolver permissive, so a day list
meant to restrict reads runs all week as its opposite. The row fails on it and names the
value (`swrr.reader_days is "1,2,3", not a list of days`), quotes the shape the setting
reads, and says what is left: a list whose remaining entries are days keeps them, and the
row says how many.

One row can be about more than one of these at once, so it names **every** problem it finds
and not the first. The two settings are refused independently, and an operator who fixes the
windows and redeploys should not hear about the days on the next preflight — a second deploy
for a sentence that would have fitted on this row — while the boot audit had been reporting
both from the beginning. The verdict is the loudest problem in the list, so a refusal beside
a warning is still a `FAIL`, and each problem is dated from *its own* finding: the record
holds one entry per finding key, and quoting the first key on file would put a date on a
problem the row is not reporting. Two refused settings therefore print two `suggestion`
lines, one repair each — and the same shape is what `pgcat files` prints its file problems
in, one line per problem where the package can name the repair.

Both failures end with a line that is not a check. A refused value that names its own
replacement is printed in the shape the setting reads, so the repair is a paste rather
than a translation — `swrr.reader_windows = [['start' => '10:00:00', 'end' => '14:20:00']]`
for the flat string, `swrr.reader_days = [1, 2, 3]` for `'1,2,3'` — and the row's `FAIL`,
the counts and the exit code are the same whether it is printed or not. A well-formed entry
beside the refused one is repeated exactly as it was written, extra keys and all, since that
is the value the setting already accepts. Where the refused value does not reduce to one
replacement there is no line at all: an overnight range (`'22:00-06:00'`) has no equivalent
this resolver could enter, `'9:00-14:20'` has a bound the resolver silently reads as
midnight, `'10:00 to 14:20'` is not a range, and `'mon'` is not a day. The package explains
the shape and stops, because a guess printed as a fix is worse than the sentence it
replaces. `ReaderWindows::suggestion()` and `ReaderDays::suggestion()` hold that rule;
`docs/reader-windows-refusal.md` lists which values get a line and why the rest do not.

The pgcat rows follow the same rule, and they are where it is easiest to see why it is a rule
rather than a nicety. `pgcat gate` prints `swrr.pgcat.enabled = false` when the switch is armed
where pgcat cannot act: the repair its own sentence already names, in the shape a report can be
acted on without being read as English — and, in `--json`, a string a gate can select on rather
than a clause buried in a `detail`. `pgcat supervisor` prints the setting line for the two faults
that reduce to a command, an unquoted program name and a command left empty. `pgcat files` prints
one per problem it can repair, and the two kinds are the two the package knows rather than guesses:
a **mode** for a path this installation has chosen and cannot use, and a **setting line** for an
empty key whose value the published config ships. A line's shape says where it goes — `chmod …` is
run, `swrr.pgcat.… = …` is pasted — which is what a gate binding to `suggestions` needs to know. A
path that is not there, and an empty `readers_path`/`no_readers_path`, still get none: the file has
to be put there by whatever installs pgcat, and the package will not name a value it would have to
guess at. `PgcatConfigFlipper` holds all of it — `suggestionForGate()`, `suggestionForSupervisor()`
and `fileProblems()` — so every line comes from the class that knows which setting a flip reads and
which file it touches — and a `FAIL` stays a `FAIL` whether a line is printed under it or not.

A `FAIL` on `pgcat files` is the one that would otherwise wait for the window to
open: the application boots, `pgcat gate` passes, and the flip throws at the moment
traffic was supposed to switch. Seeing it here means the flip could be repaired
before that moment rather than during it.

`pgcat supervisor` is the same failure one step later. `pgcat files` proves the file a
swap writes is reachable; the swap also runs a shell command, and everything about
that command is invisible to a file check — whether the executable resolves for the
user the flipper runs as, whether the program name reaches supervisorctl unchanged,
and whether supervisord knows that name. All four ways it can fail leave the file
already replaced:

```
FAIL  pgcat supervisor    a flip would run supervisorctl signal HUP pgcat:*, but pgcat:*
                          is unquoted: the shell may expand it before supervisorctl sees
                          it. Write supervisorctl signal HUP "pgcat:*" — the quoted name
                          is the one supervisorctl receives unchanged
      suggestion          swrr.pgcat.reload_command = 'supervisorctl signal HUP "pgcat:*"'
FAIL  pgcat supervisor    supervisor does not know "pgcat:*": pgcat:*: ERROR (no such
                          group). The name has to match what supervisord runs: a group
                          called pgcat is addressed as "pgcat:*", a single program by
                          its own name. supervisorctl status says supervisord runs 2
                          program(s): pgcat_x:pgcat_00, pgcat_x:pgcat_01 — the closest
                          are "pgcat_x:pgcat_00", "pgcat_x:pgcat_01", which are the
                          names to write, or the whole group "pgcat_x:*" — a flip
                          refuses before it swaps the file, so nothing is replaced and
                          no mode is recorded
```

The first of those two carries a `suggestion` and the second does not, which is the whole rule
in one screen: the unquoted name reduces to a command the package can write down exactly (and
names the key a flip reads — `reload_command` here, because `use_reload` is on), while "the
program supervisor does not know" is repaired somewhere the package cannot write down. It
can name that repair's *candidate*, though: a name is what this fault costs, so the row asks
supervisor the one question that answers it — what it is running at all — and reports the
programs nearest the configured name, nearest first. The line stays absent because a close
name is a ranked answer for a reader, and a `suggestion` is a value a gate may apply without
reading it. The row states the fault either way, and the file is not swapped either way.

The row asks supervisor rather than guessing, and asks it read-only: the command it runs
is the flip's own with `status` in the verb position, `supervisorctl status "pgcat:*"`,
so nothing is restarted or signalled. When that answer is `no such group`/`no such
process` — the fault whose repair is a name — it asks once more, `supervisorctl status`
with no program, which lists every program supervisord is running; nothing else ever runs
that second command, so a command that works costs one process as before. The command itself comes from
`PgcatConfigFlipper::supervisorCommand()`, the method `swap()` uses, so the row cannot
describe a different command than the flip performs — including which of the two it
picks: the reload command when `use_reload` is true, the restart command otherwise.
A command that does not invoke supervisorctl (systemd, a wrapper script) is checked for
resolution only, and the row says so rather than implying it asked supervisor about
something. Like `pgcat files`, it is moot while the flipper is not armed.

The verdict behind all of this is one object — `Pgcat\SupervisorStep::inspect()` — which
the row, the flip's preflight and `--dry-run` all read, so a row that passes while a flip
refuses is impossible, and the sentence an operator reads is the same one in all three
places. The decision behind the read-only derivation, the quoting rule, the four ways the
step can fail, and what a flip now does about them is written up in
[docs/pgcat-supervisor-preflight.md](docs/pgcat-supervisor-preflight.md).

### A bounded preflight: db:doctor --connection-only

An image build is the one place the preflight above cannot run. Six of its rows are questions about
things a build container does not have — the store (`store probe`, `store reachability`), the
supervisor (`pgcat supervisor`), the running pooler (`pool probe answer`) and the read path's own endpoints
(`read caps`, `standby feedback`) — and a row that cannot be answered does not go quiet: it reports
the container's own missing prerequisite as a fault of the installation being built, so an image
whose state directory is mounted at deploy time fails a build over a directory the image never owned.

`--connection-only` is the same command with those six left out. What is left is every reading that
is about *this boot, this configuration and these files*: the environment the boot read from and
whether its configuration is cached (`boot environment`), the provider swap, the factory and the
connector it would build, the published config's key set, the gate, the files a flip needs, the
replica metadata, the read path's pair, the three switches, the reader windows, the mode pgcat's file
is on, both schedule rows, and the `real query` row — which is there in every run and reports that no
query was attempted, unless `--real-test` asks for one. One *reading
inside* a row that is still asked is left out too, and it says so rather than going quiet: the
`schedule beat` row names the store the runs' mutexes live in and reports that it did not ask
whether it answers. It runs with no
store, no supervisor and no reachable database, and it still answers the question an image build is
asking — `db:doctor --connection-only --strict` exits `1` for a pgcat switch armed over a `sqlite`
connection, which is a deploy that would serve every read through a pooler that cannot front it.
A build container that has deliberately **not run the entrypoint** is the one caller that cannot
answer two of the rows the bounded run keeps: `pgcat files` and `write paths` read `/etc/pgcat`,
`/var/swrr` and the boot stamp, and `entrypoint.sh` is what creates them. `--no-runtime-paths` adds
exactly those two rows to the left-out set, and is accepted only beside `--connection-only`:

```bash
php artisan db:doctor --connection-only --no-runtime-paths --strict
```

It is deliberately a second flag rather than a widening of `--connection-only`: the six-row mode
still promises the six rows whose subject is outside the process, and a plain bounded run still asks
both path rows. The exception is the caller's, and it is named at the caller - the banner says which
two rows the flag took out, and the object publishes `no_runtime_paths: true` beside
`connection_only: true`.

```
$ php artisan db:doctor --connection-only --strict
Connection inspected: pgsql, followed connection is pgsql - no connection was named, so the package's followed connection was inspected — --connection-only: pgcat supervisor, pool probe answer, read caps, standby feedback, store probe, store reachability were not asked, because each one reaches something a build container may not have

  database.default  pgsql

PASS  boot environment    this boot read settings from /app/.env, and the configuration is cached at /app/bootstrap/cache/config.php — not older than that file, so the values the rows below read are the ones these files spell
FAIL  pgcat gate          swrr.pgcat.enabled is true but pgcat will never act: connection "pgsql" uses driver "sqlite", and pgcat only fronts PostgreSQL. …
      suggestion          swrr.pgcat.enabled = false
…

13 checks: 11 passed, 1 warning, 1 failed
This installation will not behave as configured.
```

The line under the banner is the connection this run followed, spelled as the key it was read from —
`db-manager.swrr.connection` when the installation set it, `database.default` when the package fell
back — which is the fact an image gate logs and the reason *unset* and *set to the default* are not
the same line. The object publishes the same pair as `swrr_connection` beside `default_connection`.

One reading is still a question about the outside world, and a gate that has to prove a server is
there can ask for it: `--real-test` puts one real query — `select 1`, the statement `/health/db`
runs — to that same connection, and `real query` reports the answer and the milliseconds it took.
No other row opens a connection, which is why an installation can read exactly as documented while
nothing behind it answers, and why the deploy's own pooler gate runs exactly this. The flag is what
keeps the mode's promise rather than what breaks it: without it the row passes saying nothing was
connected to, so a bounded run asked nothing of a database — and a gate selecting the row by name
can tell that from a query that passed.

```bash
php artisan db:doctor --connection-only --real-test --strict     # and prove the pooler answers
php artisan db:doctor --connection-only --real-test --json | jq -e '.real_test and .exit_code == 0'
```

The bounded run is not a quieter doctor. The rows it does ask are built by the same code, print the
same sentences and reach the same verdicts; `gateFailed()` is the same rule; the object is the same
envelope, and the run *says which rows it left out* - the banner names them and the object carries
`connection_only: true` - so a gate that requires a row can see that this report was never going to
contain it. That is the whole contract: `checks` is the full run's list, less those six - and, when
`--no-runtime-paths` is passed, less `pgcat files` and `write paths` too - in the order the full
run asks them.

```bash
php artisan db:doctor --connection-only --strict --json | jq -e '.connection_only == true'
php artisan db:doctor --connection-only --no-runtime-paths --strict --json \
    | jq -e '.connection_only == true and .no_runtime_paths == true'
```

It does not judge the six rows as unreachable, which would be a comment on a container's network
rather than on the installation, and it does not refuse to run where they are reachable: a row a
bounded run asks is the row a full run asks, and the two answers are the same. Only the six that
reach outside the process are missing, and only because a build container cannot answer them;
`--no-runtime-paths` adds the two the entrypoint has not yet created, and only when the caller says
its container skipped it.

### The deployment contract as a gate: db:doctor --contract

The rows above are named after the mechanism each one reads — `variant shape`, `pgcat supervisor`,
`store reachability` — which is the right name for a reading and the wrong one for an obligation. A
deployment has to have a pinned pooler, a writable state directory and a supervisor that can be
spawned, and those are stated in
[docs/deployment-contract.md](docs/deployment-contract.md) as requirements. Until now a pipeline
that wanted to fail a deployment over them carried a list of row names in its own script, which is a
copy of that record rather than the record.

`--contract` asks for the same run and reports those requirements instead: one row per requirement,
named by the key the record states it with, its verdict the loudest verdict among the rows behind
it. Nothing is read twice and nothing new is judged — `Support\DeploymentContract` maps requirement
to rows, and every row the table above documents is behind at least one requirement, so a contract
run asks every question a plain one asks:

```
$ php artisan db:doctor --contract
Connection inspected: pgsql, followed connection is pgsql — --contract: 13 requirements, each answered by the rows behind it

PASS  wiring             the package in charge of reads, on the settings this boot read. Readings: 'boot environment' PASS, 'provider swap' PASS, … — every reading behind this requirement was asked and none failed
FAIL  configuration      a configuration the package reads as written. Readings: 'pgcat gate' FAIL, 'replica metadata' PASS, … — 'pgcat gate' — swrr.pgcat.enabled is true but pgcat will never act: …
      suggestion          swrr.pgcat.enabled = false
…
PASS  health-endpoint    the health endpoint as a machine's surface — not judged here: whether a monitor or a load balancer reads /health/db, and what the container's own health check asks, is the deployment's — no row here can see either

13 checks: 11 passed, 1 warning, 1 failed
A requirement of the deployment contract is not met: the rows above name the reading that failed.
```

The detail names every reading and its verdict before it names the problem, so a reader who has never
seen the row list still learns which one refused; the sentences and repairs are the rows' own strings,
carried up rather than re-worded. A requirement no row can answer — the health endpoint's monitoring is
the one — passes with a detail that says it was **not judged**, because the package cannot fail a
deployment over a fact it never read, and a `PASS` that did not say so would read as a check that ran.
The exit rule is `gateFailed()` over the requirements' tally, so `--strict` still fails on the first
warning, and `--json` publishes the requirement rows in the same envelope and shape as any other run:

```bash
jq -e '.checks[] | select(.name == "configuration") | .verdict == "PASS"' contract.json
jq -e '[.checks[] | select(.verdict == "FAIL") | .name] | length == 0' contract.json
```

`--connection-only` composes, and a requirement whose readings that mode left out says which ones it
did not ask — a short contract run is short *and* says why. `--config-file` is refused beside it: a
file is not a deployment. The mapping is held to the record by
`tests/Unit/Docs/DeploymentContractTest.php`, in both directions — every key in the record's table is
a requirement, and every row the table above documents is behind one — so a new reading has to be
placed in the contract before a deploy can move to `--contract`, and a requirement cannot survive in
the record after the row that answered it is gone.

### The preflight as data: db:doctor --json

A deploy gate should not parse the table either. `--json` writes one object and nothing
else — every row as `checks`, each with the verdict it reached and the repairs it carries,
the run's `counts`, the `verdict` for the run, and the `exit_code` the process exits with —
so the whole of stdout is the report. It is the same flag, envelope and rule as
`db:pgcat-flip --json`, so the package has one machine-readable contract rather than one per
command:

```
$ php artisan db:doctor --strict --json
{
    "command": "db:doctor",
    "connection": "pgsql",
    "swrr_connection": null,
    "default_connection": "pgsql",
    "strict": true,
    "connection_only": false,
    "real_test": false,
    "verdict": "FAIL",
    "exit_code": 1,
    "counts": {
        "checks": 11,
        "passed": 7,
        "warnings": 1,
        "failed": 3
    },
    "checks": [
        {
            "name": "provider swap",
            "verdict": "PASS",
            "detail": "WeightedDatabaseServiceProvider is in charge, weighted manager bound",
            "suggestions": []
        },
        {
            "name": "weighted factory",
            "verdict": "PASS",
            "detail": "db.factory is Uak35\\WeightedDbManager\\Database\\Weighted\\WeightedConnectionFactory",
            "suggestions": []
        },
        {
            "name": "published config",
            "verdict": "PASS",
            "detail": "config/db-manager.php is published, differs from the sample, and declares the current key set (generation = 1)",
            "suggestions": []
        },
        {
            "name": "pgcat gate",
            "verdict": "FAIL",
            "detail": "swrr.pgcat.enabled is true but pgcat will never act: connection \"sqlite\" uses driver \"sqlite\", and pgcat only fronts PostgreSQL. ... — recorded unresolved since 2026-09-20T08:15:00+00:00",
            "suggestions": ["swrr.pgcat.enabled = false"]
        },
        {
            "name": "pgcat files",
            "verdict": "PASS",
            "detail": "swrr.pgcat.config_path is readable; swrr.pgcat.readers_path is readable; swrr.pgcat.no_readers_path is readable",
            "suggestions": []
        },
        {
            "name": "pgcat supervisor",
            "verdict": "PASS",
            "detail": "supervisorctl resolves to /usr/bin/supervisorctl and knows \"pgcat:*\"",
            "suggestions": []
        },
        {
            "name": "replica metadata",
            "verdict": "WARN",
            "detail": "no read replicas on [pgsql] — every read uses the writer",
            "suggestions": []
        },
        {
            "name": "switch values",
            "verdict": "PASS",
            "detail": "swrr.pgcat.enabled on, swrr.pgcat.use_reload on, swrr.allow_local_fallback on — each reads as on or off, so nothing is refused",
            "suggestions": []
        },
        {
            "name": "reader windows",
            "verdict": "FAIL",
            "detail": "reader_windows[0] is \"10:00-14:20\" — each window must be an array like ['start' => '10:00:00', 'end' => '14:20:00'] — a string such as '10:00-14:20' is not a window. Refused: nothing is left to apply, so reads use the replica pool at every hour",
            "suggestions": [
                "swrr.reader_windows = [['start' => '10:00:00', 'end' => '14:20:00']]"
            ]
        },
        {
            "name": "store probe",
            "verdict": "PASS",
            "detail": "at most one PING every 60 seconds, throttled by the record at /tmp/swrr-audit.json, which is writable",
            "suggestions": []
        },
        {
            "name": "store reachability",
            "verdict": "FAIL",
            "detail": "[redis(default)] could not serve a read: Connection refused [tcp://10.0.0.7:6379] — reads fall back to an in-process rotation that is not shared between workers",
            "suggestions": []
        }
    ]
}
```

*The report carries the rows in the order the table prints them, and `detail` is the row's own
detail — the same string, unwrapped rather than folded into the terminal's width. The `pgcat gate`
detail is abbreviated above with a trailing `...`; a real one is several sentences long.* The key set
is fixed and always present — an empty list where a run has nothing for a key — so a rule never has to
check whether a field exists:

```bash
php artisan db:doctor --strict --json > preflight.json
jq -e '.exit_code == 0' preflight.json
jq -e '.counts.failed == 0' preflight.json
jq -e '.checks[] | select(.name == "store probe") | .verdict == "PASS"' preflight.json
jq -e '.checks[] | select(.name == "reader windows") | .suggestions[]' preflight.json
```

`verdict` is one of three strings, at both scopes — the same three the table prints in its left
column, rather than a second vocabulary for the same fact:

| verdict | what it means                                                                                                        |
|---------|----------------------------------------------------------------------------------------------------------------------|
| `PASS`  | the check passed — and, for the run's own verdict, so did every row                                                  |
| `WARN`  | the check found a setting that cannot act but is not refused — and, for the run, nothing failed and something warned |
| `FAIL`  | the check refused a value — and, for the run, a row failed                                                           |

The run's `verdict` is the **loudest row** rather than a second opinion about the run, and it is
deliberately not read back out of `exit_code`: under `--strict` a warning exits `1` while every row is
`PASS` or `WARN`. So a gate that wants to know whether the *installation* is broken asserts on
`verdict`, one that wants the *gate's* decision asserts on `exit_code`, and the two fields that join
them are `strict` and `counts`:

```bash
jq -e '.verdict != "FAIL"' preflight.json                                   # is anything actually broken?
jq -e '.exit_code == 1 and .verdict == "WARN" and .strict' preflight.json    # ...or is this just --strict?
```

Two things to know about the row list. It is not a fixed length: a `db` that does not resolve to the
weighted manager leaves the ten configuration rows and no replica rows at all, and a
`--connection-only` run leaves six more out by design, so select a row by
`name` — the row's identity, and the same string the table prints — rather than by position. Nor is a
row's presence the same claim as its verdict: `real query` is in every run and passes saying it was
not asked unless `--real-test` asked, which the object states as `real_test`. And
`detail` is prose written for a reader, naming paths and commands and supervisor's own output on the
platform that ran it; assert on `name`, `verdict` and `exit_code`, which are the contract, and treat
`suggestions` as the repairs a row offers rather than as a substitute for reading the row.

The one-liners above are what a person types at a prompt. What a deploy pastes is the gate below:
**the rows this pipeline treats as blocking are named in it**, editing that list is the whole of
configuring it, and it refuses the deploy — printing the rows — when one of those rows is not `PASS`
(a `WARN` on a row you named is a row you said must pass) or when some row `FAIL`ed, which the run's
own `verdict` folds. The object decides and not the exit code: the command's status is discarded on
purpose, so a preflight that never got written is an empty file, and `jq` refuses that as loudly as a
failing row does.

```bash
# The deploy gate: name the rows your pipeline treats as blocking, and this refuses the deploy —
# printing them — when one is not PASS, or when any row failed.
php artisan db:doctor --strict --json > preflight.json || true

jq -e '
  ["provider swap", "weighted factory", "store reachability"] as $blocking
  | . as $preflight
  | [$preflight.checks[]
     | select(.name as $row | $blocking | index($row))
     | select(.verdict != "PASS")]
  | if length > 0
    then error("refusing to deploy: " + (map("\(.verdict)  \(.name)") | join("; ")))
    elif $preflight.verdict == "FAIL"
    then error("refusing to deploy: the preflight failed — "
               + ([$preflight.checks[] | select(.verdict == "FAIL") | .name] | join(", ")))
    else true
    end
' preflight.json
```

A gate is a promise about field names, and field names are what a later commit changes. So this block
is read back by `tests/Unit/Docs/DoctorGateTest.php`, which runs *this* program through `jq` against a
report a real `db:doctor --json` run produced: a clean preflight it must ship, and two it must refuse
— a named row that warned, and a run whose unnamed row failed — each while naming the row it refused
on. Every row the gate names must also be a row a run really produces, because a renamed row is the
one failure the gate cannot report: it would simply match nothing, and pass.

`--json` changes the report and nothing else: the same checks run, the code is the one `gateFailed()`
computed, and nothing is written either way. It composes with `--strict`, which is how a pipeline will
pass it, and there is no combination to refuse — a doctor is not a daemon, so a report cannot be
untrue of the run that produced it. Every key a gate selects on is the same in both modes; the only
difference is the keys that name the *subject* — `connection`, the `swrr_connection` the setting was
written with (`null` when it says nothing) and the `default_connection` that followed, for a run of an
installation; `config_file` for a run of a file (see below) — and the one flag that changes what a run
*asks*, `connection_only`. The verdicts above are read back out of this table by
`DbDoctorTest::test_every_json_verdict_is_documented`, the same guard the flip's kind table has, so a
verdict cannot be introduced without documenting it or documented without something producing it. The
decision — including the three candidates it shares with the flip's record, and the two that are the
doctor's own, a rows-free envelope and a per-row exit code — is in
[docs/db-doctor-json.md](docs/db-doctor-json.md).

### Vetting a config before it is deployed: db:doctor --config-file

A deploy that changes `config/db-manager.php` has one moment the preflight above cannot serve: the
branch's config is a candidate, and the configuration installed on the host is the *old* one. Every
row of the preflight is a question about a running installation — which provider binds `db`, whether
the gate can act, whether the files exist, what the replicas weigh, whether the store answers — and one
run against a candidate on a host running the incumbent would answer all of them about the incumbent
and print the candidate's name above them.

`--config-file=path` asks the other question. It reads one config file and reports the values the
package would *refuse* in it, exiting `1` if there are any, so a pipeline can fail the build before
anything is deployed with that file. The two files a deployment can change are read for what each
holds: a `config/db-manager.php` for its switches and reader windows (as below), and a
`config/database.php` for the replica metadata in the read list of the connection named on the
command line — the `connection` argument, `pgsql` by default. A file holding both blocks is judged
for both.

```bash
php artisan db:doctor --config-file=config/db-manager.php
php artisan db:doctor --config-file=config/database.php
php artisan db:doctor --config-file=config/db-manager.php --json | jq -e '.exit_code == 0'
```

```
Config file vetted: config/db-manager.php — the values it would be refused for, read without the installation

PASS  config file         config/db-manager.php read as an array holding a "swrr" block — its switches and reader settings are judged below
FAIL  switch values       swrr.pgcat.enabled is "flase" — a switch is on or off — true/false, 1/0, or the strings '1'/'0', 'true'/'false', 'on'/'off', 'yes'/'no'. Refused: the switch falls back to off — the value this setting documents — so the flipper is inert and no pgcat file is swapped.; swrr.pgcat.use_reload is "maybe" — …; swrr.allow_local_fallback is "nope" — …
FAIL  reader windows      swrr.reader_windows is "10:00-14:20", not a list of windows — each window must be an array like ['start' => '10:00:00', 'end' => '14:20:00'] — a string such as '10:00-14:20' is not a window. Refused: nothing is left to apply, so reads use the replica pool at every hour.; swrr.reader_days is "1,2,3", not a list of days — …
      suggestion          swrr.reader_windows = [['start' => '10:00:00', 'end' => '14:20:00']]
      suggestion          swrr.reader_days = [1, 2, 3]

3 checks: 1 passed, 0 warnings, 2 failed
A value in this file would be refused: a boot of it runs on the defaults, and logs the refusals above.
```

It is not a quieter doctor, it is a different subject: read the file and nothing else. No container
binding, no `db-manager` repository, no boot audit, no database and no Redis are touched — the store is
never probed, there is no provider row to pass, and the mode answers even when the package cannot boot
at all. The rows it does print are the same rule the installation rows apply, from the same classes
(`Support\SwitchValue`, `Support\ReaderWindows`/`ReaderDays`, and the flipper's own reader for its two
switches), so a value this mode passes is a value the next boot will not refuse. Nothing is dated: a
boot record holds findings about the installation, and the candidate has never been booted.

What it reports is the **refusals** — the values the package will not read. The rest of what `reader
windows` says on a running installation, "this reads as a window but can never be entered", needs the
resolver built over the value, and the switch warnings need the boot: `db:doctor --strict` on a real
deployment is where those fail a pipeline. `replica metadata` is no exception to that line, and it is
the reason the line is drawn at the resolver rather than at "anything a file can be asked":
`Support\ReplicaMetadata` classifies one replica array on its own — it is the classifier the boot
audit refuses on — so a candidate read list can be refused here without a resolver. A weight the next
boot would refuse therefore cannot pass this vet.

The rows are `config file` (readable, an array, a `swrr` and/or a `connections` block, and nothing
printed while it was read — a config file that echoes is a warning, because `config:cache` would bake
those bytes into the cached file) and, for each block the file holds: `replica metadata` for the named
connection's read list, `switch values` and `reader windows`. `--strict` and `--json` work as they do
everywhere, and `config_file` replaces the connection pair in the object. A file that is not there, is
not an array, holds the `swrr` block itself instead of returning it, or holds a `connections` block
without the connection the run named, fails with the mistake named — a vet that reported no refusal
for a file it never read would be worse than no vet at all.

### Flipping: `db:pgcat-flip`

The flip's exit code is the same kind of contract as the sweep's and the preflight's — it is
what a scheduler, or a `--dry-run` gate on a deploy, branches on — so it is written the same
way:

| what the run found                                            | exit |
|---------------------------------------------------------------|------|
| a flip applied, nothing to do, or skipped by another instance | `0` |
| a running pooler that could not answer for a pool, so the config was re-applied | `0` |
| a flip that was forced                                        | `0` |
| the container's boot window had closed                        | `0` |
| the readers mode was deferred and the writer-only fallback stayed in place | `0` |
| a rehearsal, whether it would flip, would not, or was forced  | `0` |
| the flipper is not armed for this connection                  | `0` |
| `--status`: a state report was asked for                      | `0` |
| a step a flip needs did not work, or a rehearsal of one       | `1` |
| a flag combination that is refused                            | `1` |
| the container has no pgcat flipper                            | `1` |

The rule behind the table is one sentence: non-zero exactly when the run could not do what it
was asked. Applying a flip, having nothing to apply, and being skipped by another instance are
all the run doing its job, so a scheduler never has to read the output to tell them apart —
whereas a step that did not work, or a request that was refused before it started, is a run that
did not happen. The refusals are `--force-mode=sideways`, which is not a mode,
`--dry-run --watch`, which would be a daemon whose every pass is a rehearsal, and
`--pool-probe` without `--status`, which would ask the pooler for an answer nothing prints.

Every row is pinned by
`DbFlipPgcatCommandTest::test_the_exit_code_is_a_function_of_what_the_flip_would_do`, which
builds each state as a real installation in a temp directory and asserts the code, the line
beside it, the file it did or did not touch, and whether the run recorded a mode. The table is
then read back out of the README by
`DbFlipPgcatCommandTest::test_the_matrix_agrees_with_the_readme_exit_table`, the same guard the
sweep and the preflight have — so a case cannot be documented without a cell behind it, and a
cell cannot be added without documenting it. The three other places this README says what the
flip exits — the rehearsal recipe, the boot-window bullet, and the disarmed-flipper row under
[Pgcat](#pgcat) — are compared with the row each one restates by
`DbFlipPgcatCommandTest::test_the_prose_that_restates_the_table_states_the_same_codes`, because a
second statement of a code is a second thing to keep in step.

One state the table names is not a row of that matrix and has a test of its own: `--status`
wins when a rehearsal is asked for in the same run, because its only evidence is the line the
*other* branch did not print. What each flag does, and which half of a flip a rehearsal can
prove, is under [Pgcat](#pgcat).

### The JSON report: one object for a pipeline

A pipeline should not parse a rendered report. `--json` writes one object and nothing else — the
verdict, the code the process exits with, and the evidence of whichever route produced it — so
the whole of stdout is the report:

```
$ php artisan db:pgcat-flip --dry-run --json
{
    "command": "db:pgcat-flip",
    "kind": "would_flip",
    "exit_code": 0,
    "reason": "the mode has never been applied, so a first flip would run",
    "error": null,
    "mode": "readers",
    "previous_mode": null,
    "steps": [
        {"step": "lock", "outcome": "done", "detail": "taken and released: /…/pgcat-flip.lock"},
        {"step": "read source", "outcome": "done", "detail": "/…/pgcat-readers.toml (35 bytes)"},
        {"step": "supervisor check", "outcome": "done", "detail": "supervisorctl resolves to /…/supervisorctl and knows \"pgcat:*\": pgcat:pgcat_00 RUNNING pid 4242, uptime 0:12:34"},
        {"step": "write temp", "outcome": "done", "detail": "/…/pgcat.toml.tmp.47388 (35 bytes)"},
        {"step": "remove temp", "outcome": "done", "detail": "the rehearsal leaves nothing behind"},
        {"step": "rename", "outcome": "would", "detail": "/…/pgcat.toml.tmp.47388 → /…/pgcat.toml (the content would change)"},
        {"step": "supervisor", "outcome": "would", "detail": "/…/supervisorctl restart \"pgcat:*\""},
        {"step": "state file", "outcome": "would", "detail": "/…/pgcat-flip-state.json (writable, left as it is)"}
    ],
    "status": null,
    "fatal": false,
    "degraded": false,
    "cause": null,
    "evidence": {}
}
```

*The report pretty-prints each step over several lines and names real paths; they are shown one
per line here.* `db:pgcat-flip`, `db:probe-replicas` and `db:replica-status` all write this
envelope: the same five keys in the same positions — `command`, `kind`, `exit_code`, `reason`,
`error` — and then the evidence of whichever command and route produced the object. It is defined
once, in `Console\JsonEnvelope`, so there is one place that says what a report leads with;
`db:doctor --json` is the exception, and says so in [its own
record](docs/db-doctor-json.md) — what a gate asserts of a preflight is *rows*, and a run of a
flip or a sweep is one verdict.

The key set is fixed and always present — `null`, or an empty list, where a route
has nothing for a key — so a rule never has to check whether a field exists:

```bash
php artisan db:pgcat-flip --dry-run --json > rehearsal.json
jq -e '.exit_code == 0 and .kind == "would_flip"' rehearsal.json
jq -e '[.steps[].outcome] | all(. == "done" or . == "would")' rehearsal.json
```

`kind` is the verdict, from one vocabulary:

| `kind`                                                                                                                    | what it means                                                                | exit |
|---------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------|------|
| `flipped`                                                                                                                 | a flip applied                                                               | `0`  |
| `repaired`                                                                                                                | a running pooler was not answering for a pool, so its config was re-applied — including the mode a run has just applied, where the repair is a restart on the file that was written | `0`  |
| `no_change`                                                                                                               | the mode on record already matched, so nothing was done                      | `0`  |
| `skipped`                                                                                                                 | another flipper instance held the lock                                       | `0`  |
| `window_closed`                                                                                                           | the boot window had closed before the flip converged                         | `0`  |
| `readers_deferred`                                                                                                        | the readers mode was deferred and the writer-only fallback stayed in place   | `0`  |
| `disabled`                                                                                                                | flipping is off, or pgcat cannot front this driver                           | `0`  |
| `status`                                                                                                                  | a state report was asked for (`--status`)                                    | `0`  |
| `would_flip`                                                                                                              | a rehearsal proved a flip would apply                                        | `0`  |
| `would_not_flip`                                                                                                          | a rehearsal found nothing to do                                              | `0`  |
| `would_defer_readers`                                                                                                     | a rehearsal found the readers mode would be deferred onto the writer fallback | `0`  |
| `failed`                                                                                                                  | a step a flip needs did not work — a flip, or a rehearsal of one             | `1`  |
| `refused`                                                                                                                 | a flag combination was refused before anything was read                      | `1`  |
| `unbound`                                                                                                                 | the container has no pgcat flipper                                           | `1`  |

`fatal`, `degraded`, `cause` and `evidence` are the structured disposition, so a gate decides
without matching a sentence:

| disposition | kinds | what a gate does |
|---|---|---|
| `fatal: true` | `failed`, `refused`, `unbound`, and a `skipped` whose `cause` is a shape refusal | do not promote |
| `degraded: true`, `fatal: false` | `readers_deferred`, `would_defer_readers` | promote, and warn: the writer-only fallback is serving, and `evidence.pools` names the reader it could not reach |
| `fatal: false`, `degraded: false` | `flipped`, `no_change`, `repaired`, `window_closed`, `disabled`, `status`, `would_flip`, `would_not_flip`, and a `skipped` caused by `lock_held` | proceed |

`cause` is a stable machine code, not a sentence: a `VariantShape` problem (`variants_equal`,
`write_pool_missing`, `read_pool_missing`, `reader_pool_in_writer_only`, `header`,
`unresolved_pool`), a run's own (`reader_endpoint_unresolved`, `writer_fallback_unusable`,
`lock_held`, `window_closed`, `pool_unanswerable`, `exception`), or `no_change`/`step_failed` for
a rehearsal. `evidence` carries the structured detail: `{"pools": ["reader_db_1"], "fallback":
"writer"}` for a deferral, and `{"pools": ["writer_db_1"]}` for a shape refusal. `reason` and
`error` stay for a person.

`mode` and `previous_mode` are the modes the run is about. A `status` report carries its two
inside `status`, which is the flipper's own `status()` array - with `null` for an unset path
rather than the `(not set)` the table substitutes, because a job has to be able to test a path
for being unset. `steps` is a rehearsal's pipeline and empty for every other route; `reason` and
`error` are the sentence a refusal or a failure would otherwise have printed down a human
channel.

Two things `--json` does not do. It does not move a single exit code —
`DbFlipPgcatCommandTest::test_the_json_report_is_the_same_run_as_one_object` runs this whole exit
matrix twice, once for the rendered report and once for the object, and asserts the code, the
file and the record are the same either way. And it cannot be combined with `--watch`: a report a
machine reads is one object, and a daemon would print one every interval without ever reporting a
verdict for the run. The kinds above are read back out of this table by
`DbFlipPgcatCommandTest::test_every_json_kind_is_documented_with_its_exit_code` — the same guard
the exit tables have, so a kind cannot be introduced without documenting it or documented without
something producing it.

## Reporting failures from your own code

```php
try {
    DB::select('SELECT …');
} catch (\Illuminate\Database\QueryException $e) {
    app('db')->markReplicaFailed('10.0.1.11', 5432, $e->getMessage());
}
```

The replica is excluded from routing for an exponentially growing cool-down (30 s, 60 s, 120 s … capped at 30 min) and
retried afterwards.

## Layout

```
src/Database/Weighted/   SWRR algorithm, weight resolver (and the exclusions it reports),
                         health monitor, state stores, connection factory, window resolver,
                         manager
src/Pgcat/               pgcat.toml flipper, the supervisor step it runs afterwards, the
                         reading that holds what a flip would swap *in* against the pools the
                         pinned connection names (VariantShape), the two schedules the provider
                         registers (the per-minute entry, and the reader-window tasks), and the
                         two result value objects (a flip, and a rehearsal)
src/Providers/           WeightedDatabaseServiceProvider (replaces the framework's)
src/Console/Commands/    db:doctor, db:replica-status, db:probe-replicas, db:pgcat-flip,
                         db:pgcat-window-flip, db:pgcat-metrics
src/Http/Controllers/    DatabaseHealthController
src/Support/             ConfigValue (typed config reads), ReaderWindows/ReaderDays (what the
                         reader fallback may contain), ReplicaMetadata (what a replica's
                         weight/cpu_cores/ram_gb may be, the floors the resolver clamps at,
                         and which replica a report is naming),
                         BootAudit — findings and their record
config/db-manager.php    the sample config — `vendor:publish` copies it into the app,
                         which then owns and edits its own copy
config/app.php           Laravel 12 skeleton + the provider-swap block above
tests/                   unit tests plus a Testbench test that boots the provider
tests/Support/           fixtures the command tests build their rows from — a pgcat
                         installation in a temp directory, a stand-in supervisor, the
                         real manager with a probe's reporting calls recorded, and the
                         README read as data, so a documented exit code is asserted
                         rather than merely written down
docs/                    design records for decisions that are not obvious from the
                         code — the boot audit's store-probe timing, where its findings
                         are published, and what it does when two of them claim one key,
                         what the package does with a reader window that is not a
                         window, how the flip's supervisor step is checked without
                         taking it, which half of a flip can be rehearsed and how a
                         pipeline reads its verdict, what a deploy gate reads out of the
                         preflight, what the package does with replica metadata it cannot
                         read — at boot and in the preflight — what a resolver reports about
                         the replicas it did not use, how the documented exit codes are
                         kept in step with the code, how a number a record states is
                         kept equal to the number the code has — rendered by a command
                         where that is possible, checked where it is not — and what a
                         deployment of this package has to provide for its readings to be
                         honest
bin/tools.php            where each installed tool's entry file is written down, once
bin/tool.php             runs one of them by name: what every composer script goes through
bin/interpreter.php      which `php.exe` the machine record names, and running a script under it —
                         what bin/tool.php and bin/checks.php do before their first line of work
bin/checks.php           every local check, summed up in one summary
bin/counts.php           writes the counts a record states from the code that owns them
bin/release.php          tag-driven releases (see RELEASING.md)
bin/surface.php          the symbol reader, the surface differ, the inventory format the
                         release commands share, and the one list of the files derived from
                         the record with the commands that write each
bin/weighing.php         the four signals and the weighing release.php and blame.php share
bin/inventory.php        writes files.tsv, methods.tsv and surface.tsv, and the API.md page
                         rendered from them, from the working tree — or the record alone
                         from any ref with --at= (see RELEASING.md)
bin/api.php              renders API.md — the public API page — from that record, so the
                         rows a release weighs are also the page a consumer reads, and
                         prints the page a past tree renders with --at=REF, writing
                         nothing (see RELEASING.md)
bin/blame.php            which signal names one symbol, and what it contributed to the bump
bin/entry.php            the commit and the changelog entry it wrote, with the release that
                         published it, read back on demand rather than assembled by hand
bin/publish-config.php   publishes the sample config into an application
files.tsv, methods.tsv,  what the last release shipped — its files, their public methods,
surface.tsv              and the config keys, env vars, constants and properties a
                         consumer can name, stamped with the tag they describe,
                         refreshed by bin/release.php, backfilled for a past tag from
                         that tag's own tree with bin/inventory.php --at=REF, and read
                         back by the next release
API.md                   the same rows as a page a person reads — every class with its
                         public methods, their argument shapes, and the config the
                         package reads — rendered from the record by bin/api.php,
                         refreshed by bin/release.php in the release commit, and guarded
                         by PublicApiReportTest, so the page cannot describe a different
                         tree from the one the release weighed
```

The scripts under `bin/` are this repository's tools rather than the package's:
`.gitattributes` holds `bin/` back whole, so a copy a consumer installs carries none
of them, and a command below that runs one — `composer checks`, `php bin/counts.php`,
`php bin/api.php` — is an instruction for a checkout.

## Testing

```bash
composer install
composer test                     # the three gates CI runs: pint --test, phpstan, phpunit
composer checks                   # everything that can be checked, in one summary
php bin/tool.php phpunit --testdox   # any installed tool by name (see bin/tools.php)
```

The scripts find their interpreter rather than being handed one. Every script under `bin/` reads
`.agents/machine.local.json` — the machine record `AGENTS.md` puts before the first command that
shells out — and re-runs itself under the `php.exe` written there, so `php bin/checks.php` does its
work on the recorded interpreter whichever `php` the caller had, and a composer script, which
Composer starts with `@php`, arrives at the same one. A record naming a file that is gone, or one
that starts and does not answer as a `php`, is not a crash: the script prints why on stderr and runs
under the interpreter that started it, and the gate's `interpreter` check is the reader that reports
that state. `php bin/interpreter.php` prints the record, the resolution and this process's own
interpreter without running anything, and `php bin/interpreter.php --run <script> [args …]` runs
anything else under the resolved one — which is how a shell with no `php` on `PATH` can still run a
script that needs one.

One test in that suite needs something no other does: `PoolProbeAgainstPgcatTest` holds the pool
probe's three answers against a pgcat that is actually running. It skips unless `PGCAT_LIVE_CONFIG`
names the TOML file the pooler runs on, so `composer test:unit` needs no Docker; `PGCAT_LIVE_REQUIRED=1`
turns a missing fixture into a failure rather than a skip, and the `pgcat-live` job in
`.github/workflows/main.yml` is the working example — it starts upstream pgcat from a digest-pinned
image with that file mounted at `/etc/pgcat/pgcat.toml`, waits for the port, and runs the class by
name. [docs/pgcat-pool-probe.md](docs/pgcat-pool-probe.md) says what the fixture pins and what it
deliberately does not.

The records under `docs/` are read by the suite as well as by people: the exit tables are compared
cell by cell with the matrices the commands are written as, the test names they cite are checked
against the classes that declare them, and every count they state about this package's code is
compared with the number the code has — see [docs/prose-numbers.md](docs/prose-numbers.md).
[API.md](API.md) is checked the same way, against the inventory it is rendered from: the page has
to be the bytes the record produces, or `PublicApiReportTest` fails and names
the command that writes it.

The counts in `docs/documented-exit-codes.md` go one step further and are not written by hand at
all: `php bin/counts.php` renders them from the providers, `php bin/counts.php --check` reports
drift without writing, and `composer checks` runs that check — so after adding a matrix cell, run
the renderer rather than editing the sentence.

### The tools this package installs

Every tool a script here runs is one record of `bin/tools.php` and one row here, and the two are
compared cell by cell by `ToolTableTest` rather than kept in step by hand. **Pin** is the constraint
`composer.json`'s `require-dev` asks that package to be at; `none` is a tool that arrives with
something else instead of being required here, which is why the manifest writes its pin as `null`.
What a *machine* has installed is a different fact, and it is read where the machine is: `composer
checks` reports every installed version against its pin, so a constraint raised without a `composer
update` stops the gate instead of quietly running the older tool.

The three tools are pinned **exactly** — the version installed, no caret. A range would be a gate
that moves on its own: CI resolves a fresh `vendor/` from the manifest on every run, so `^2.0` lets a
new PHPStan release red the branch with no line changed here, which is exactly how a level-`max`
analysis came to report a check the code had always contained. An exact pin is a version a release
has to be asked for, in a commit that says so; it costs a consumer nothing, because a `require-dev`
entry is not installed for one.

This package commits **no `composer.lock`**. A lock is an application's artefact — one resolved set
for one deployment — while a library's `require-dev` states what its own tooling asks for, not what
a consumer should install; `.gitignore` excludes it, `composer validate` is asked about it only when
a repository carries one, and the exact pins above are what make a fresh resolve reproducible without
it.

| Tool | Package | Pin | What it is for |
| --- | --- | --- | --- |
| `pint` | `laravel/pint` | `1.32.1` | the formatter behind `composer lint`, and the style gate `composer test:lint` runs |
| `phpstan` | `phpstan/phpstan` | `2.3.1` | static analysis of src/ at the level phpstan.neon.dist asks for |
| `phpunit` | `phpunit/phpunit` | `11.5.57` | the test runner the suite is written for |
| `yaml-lint` | `symfony/yaml` | `none` | the linter the gate runs over the workflow YAML |

`php bin/tool.php --list` prints the same records with their entry files, and
`php bin/tool.php <tool> [arguments …]` runs one by name — which is what every composer script does,
so a script and a check cannot end up running two builds of one tool.

### Composer on Windows behind a TLS scanner

If `composer install` fails with `curl error 60 ... SSL certificate problem: unable to
get local issuer certificate` while `git` and `curl` keep working, a local antivirus or
proxy is scanning TLS and PHP does not trust its root. Run Composer through
`bin\composer-ca.ps1` instead of a bare `composer`:

```powershell
pwsh -File .\bin\composer-ca.ps1 install
pwsh -File .\bin\composer-ca.ps1 test
```

It rebuilds a CA bundle from Git's `ca-bundle.crt` plus every intercepting root in the
Windows trust store, points Composer at it with `COMPOSER_CAFILE`, and passes the
Windows-only `ext-*` platform requirements to `install` / `update` / `require` /
`remove`. The diagnosis, the manual recipe, and why the two TLS stacks disagree are in
[docs/composer-tls-windows.md](docs/composer-tls-windows.md).

`composer checks` (`bin/checks.php`) runs every applicable check and prints one
summary with one exit code: `php -l` over every file (including `bin/`), an
independent AST parse of the same files, a write-back scan of `src/` and `config/`,
`composer validate --strict`, `check-platform-reqs`, the workflow YAML, a scan of
the records for a sentence boundary that lost its space, PHPStan, Pint and PHPUnit. The schema
check asks about `composer.lock` only when the repository contains one — it is
gitignored here, so a lock a local `composer.json` edit has made stale cannot turn
the gate red over a file no clone has, which is the same question CI answers after
writing its own. It prints only failures by default (`--verbose` streams everything), takes
`--only=syntax,tests` to narrow, reports
a missing tool as a skip rather than crashing on it (`--require-all` turns that
into a failure), and can add `composer audit` with `--audit`. `--record` writes
the run it just printed to `.agents/gate.json` — the totals, the exit code, the
day and interpreter, and one row per check with its verdict, seconds and note —
which is the record `HANDOFF.md` renders its own summary from; it refuses
`--only`, because a note quoting a subset of the gate would be claiming the
checks it leaves out were not there. `--at=REF` runs the same gate on a commit
this checkout is not on, in a temporary worktree under `build/` — with `vendor/`
copied rather than linked, and the machine record moved into it — and with
`--record` adopts a green run as this checkout's record and re-renders the note's
block from it; the branch, the index and the files here are not touched, and a
red run is printed but not adopted.

The write-back scan is the one check whose subject is the shape of the code rather
than the code itself: a class that reads a file and writes that same file back is a
read-modify-write of it, which is how a key nobody knew about disappears without a
diff saying so — a write of a temp file that a `rename()` completes is followed to
the path it really replaces, and a write that merges a read taken at the write site
is the one form that needs no explanation. Every other one is named in the
`STRUCTURE_WRITE_BACKS` register at the top of `bin/checks.php`, with the reason the
copy being replaced is still the truth; a write-back that is not in the register
fails the check, and a register entry the code has left behind fails it too. The
detector is run against fixtures of its own first, so a shape it has stopped
recognising fails the check rather than reporting an empty result — the limitation
of a static scan is written up beside the register.

The records are read as prose as well. A sentence that ends and the next one that
begins with nothing between them is a word the language does not have, and it is what
an edit that eats a space leaves behind:

```
…written by the release.Diffing it is the next sentence…
```

The check reads `README.md`, `RELEASING.md` and every `docs/*.md`, and leaves fenced
blocks alone, because the code these records quote — a PowerShell member, a PHP string
concatenation, a version — is what a sentence rule reports. It needs a capital with a
lowercase letter after it as well, which is why the dotted `production.ERROR` these
records mention is not one of its findings. A finding prints the file, the line and
the join, and the detector runs against fixtures of its own first — the same rule the
write-back scan follows — so a pattern that has stopped matching fails the gate
instead of reporting no fused sentence.

`phpstan.neon.dist` runs at **level `max`** over `src` with **no ignore entries
and no baseline file** — every finding is fixed, not silenced.
[STATIC-ANALYSIS.md](STATIC-ANALYSIS.md) records the staged burn-down from
level 6, the per-level numbers and the behaviour changes that came with it.

## Releasing

Releases are cut from git tags — there is no `version` field in `composer.json`
and no version file, so a tag is the only version that can be out of date:

```bash
composer release -- --weigh --dry-run    # print the plan, change nothing
composer release -- --weigh              # promote the CHANGELOG, commit, tag
composer release -- --weigh --push       # ...and push branch + tag (or push yourself)
```

`bin/release.php` works the next version out from the latest tag (the base is
`0.0.0` when there are none) and the bump out of the changes themselves:
`--weigh` reads four signals — the Unreleased notes, the commits since the last
tag, the public surface of `src/` and `config/`, and the inventory (`files.tsv`,
`methods.tsv`, `surface.tsv`) the previous release wrote — and applies the policy in
[RELEASING.md](RELEASING.md) — a fix is a patch, a new command or config key is a
minor, a removed or renamed public symbol is a minor while 0.x and a major after
1.0.0. Declaring a smaller bump instead (`--minor`, `--major`,
`--version=X.Y.Z`) stops the release with exit code 1 and names the change that
forbids it, so a breaking change cannot be shipped as a patch. It then promotes
`## Unreleased` to the released heading with a compare link, refreshes the three
inventory files in the same commit, keeps both dev-lane branch aliases
(`dev-main`, `dev-dev`) on the line being developed, moves the three tag rows
`HANDOFF.md`'s section 3 names — the tags on the branch, the latest of them, and
the suffixless version that is not there, all three of which the tag it is about to
cut falsifies — and refuses to continue on a
dirty tree, the wrong branch, an existing tag, an empty release section, or a
commit CI has not verified — the tip of the branch has to be on the remote with a
finished, passing workflow run for it, since the release commit itself cannot have
one yet; `--skip-ci` tags anyway and says so in the plan. An empty `## Unreleased`
is the one rail `--weigh --dry-run` is let past: the notes are what a release
publishes, and a plan publishes nothing, so it reports the bump the other three
signals weigh and says in the plan that a real run refuses there. A surface change
has to be accounted for by the notes as well: the notes are the one signal a reader
ever sees, so a new public method filed under `### Fixed` is refused and pointed at
the heading that covers it — the version moves on the surface either way, and the
changelog would otherwise announce a fix — with `--allow-silent-notes` as the escape,
printed in the plan like every other one. A
version may also be a prerelease — `--version=0.0.1-alpha1`, cut from `dev` — which
promotes the notes and stamps the inventory exactly as a release does; a consumer
opts in with `minimum-stability: alpha` or a constraint like `"^0.0.1@alpha"`. The
suffixes it writes are the ones Composer's own parser reads, and the spellings it
cannot read (`0.0.1-dev.1`, `0.0.1-alpha.1`) are refused rather than written.

A dev tag is weighed as the version it *announced* rather than the one it holds:
`0.5.0-alpha1` is a prerelease of `0.5.0`, cut from the branch developing it, so the
rung is measured from the newest release at or below that line — `v0.2.0` — and
`--weigh` answers `0.5.0` rather than stepping past it to `0.5.1`. A promotion that
does not clear what the changes since the tag ask for is still refused, and the step
then comes from that same release. The measurements and the cases are in
[docs/prerelease-promotion.md](docs/prerelease-promotion.md).

[RELEASING.md](RELEASING.md) has the policy, the safety rails and the first-release
walkthrough.

## Changelog

The five defects this package was ported with — unrunnable routing, an unreadable
formula key, disagreeing factor defaults, a broken `db:probe-replicas`, a
hardcoded local-store prefix and silent degradation — are documented with their
fixes in [CHANGELOG.md](CHANGELOG.md).

## License

MIT — see [LICENSE](LICENSE).
