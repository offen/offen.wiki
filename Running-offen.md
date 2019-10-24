offen is distributed as a single binary `offen` that you can download and deploy to basically any environment. Alternatively [offen/offen][] is available on Docker Hub and wraps the same command that is described here.

[offen/offen]: https://hub.docker.com/r/offen/offen

## Main command `offen`

Running `offen` starts the actual application, listening to the port you configured. When deploying the application and exposing it to the internet, this will be the command you will be using.

It is also aliased as `offen serve`

## Subcommands

### `offen version`

Running `offen version` prints information about the revision the binary has been built from.

### `offen bootstrap`

offen writes data to a database. `offen bootstrap` ensures the configured database is set up correctly and populated with seed data.

```
Usage of bootstrap:
  -migration
        whether to run migrations (default true)
  -source string
        the configuration file (default "bootstrap.yml")
```

### `offen migrate`

Running `offen migrate` applies pending database migrations to the configured database. This is only necessary in case you have updated the binary installation and run it against the same database setup.

In case you have configured offen to run as a single node setup (which is the default), this will automatically be run on application startup. Running migrations manually really only is required in case you deploy offen as a horizontally scaling service.

### `offen expire`

Event data in offen is expected to expire and be pruned after a defined timeframe (the default value is half a year). Running `offen expire` looks for events in the configured database that qualify for deletion and removes them. This is a destructive operation and cannot be undone.

In case you have configured offen to run as a single node setup (which is the default), a job running this command will automatically be scheduled, so you will never need to run this yourself. Purging expired events manually really only is required in case you deploy offen as a horizontally scaling service.

### `offen secret`

offen requires secret random values to be provided in its runtime configuration. `offen secret` can be used to generate Base64 encoded secrets of the requested length and count.

```
Usage of secret:
  -count int
        the number of secrets to generate (default 1)
  -length int
        the length in bytes (default 16)
```

The default length of 16 is a good default for the secrets required for configuring the application.