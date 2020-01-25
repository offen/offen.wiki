## Test Drive

If you just want to experiment with Offen or give it a quick test drive, you can [download the latest binary][repo-releases] for your OS and run the application in demo mode on your local system. It's even easier if you have Docker installed:

```
docker run --rm -it -p 9876:9876 offen/offen:latest demo -port 9876
```

Head to `http://localhost:9876` and start your testing.

[repo-releases]: https://github.com/offen/offen/releases

## Production requirements

In case you want to use Offen for collecting usage data in a production setup or similar, there are a few requirements to consider.

### Running the application as a service

Offen is a single binary that binds to a TCP port and listens for incoming traffic. This means that in a production setup you will need to ensure the process is always running and restarts on failure or system restart.

Choice of tools for this task depends heavily on your host OS. Alternatively, you can use the official Docker image that wraps the binary to have a unified interface across operating systems for this task.

### Running the application behind a reverse proxy

Offen itself is hardened in order to be exposed to the public internet directly. You still might want to use a reverse proxy like Apache or nginx in front of the process. This lets you leverage its buffering and caching capabilities, thus making the application easier to configure and run more smoothly in times of heavy load.

See the configuration section below for how to run Offen behind a reverse proxy.

### Usage of a subdomain

Offen uses the [Same-origin policy][sop] for protecting usage data from being accessed by third party scripts.

In a hypothetical scenario where you are using your Offen instance to collect usage data for the domain `www.mywebsite.org`, your Offen instance should be bound to a _different_ subdomain of _the same_ host domain, e.g. `offen.mywebsite.org`. This ensures that
1. usage data is readable for that domain only
1. third-party cookie restrictions do not apply

In the above scenario you would use Offen on your website by embedding the following script:

```html
<script src="https://offen.mywebsite.org/script.js" data-account-id="<YOUR_ACCOUNT_ID>"></script>
```

In case you would use the script on a website running on an entirely different host domain, usage data would be collected for users that have third party cookies enabled only.

[sop]: https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy

### https protocol

Offen itself __requires to be served using SSL__. This enables us to guarantee data is being transmitted without the possibility of third parties intercepting any communication. In case you do not have a SSL certificate for your Offen subdomain, you can configure Offen to automatically request and periodically renew a free certificate for the subdomain it is running on from [LetsEncrypt][lets-encrypt]. See the configuration section below for how to use this feature.

In case you do have a SSL certificate for the domain you are planning to run Offen on (e.g. a wildcard certificate for your top domain), pass the certificate's location to the runtime configuration and Offen will use the certificate. See the configuration section below for information on how to do so.

While Offen can take care of itself being run using SSL, the protocol used to serve the host document also matters, as it defines whether browsers [consider the execution context secure][secure-context] or not. This means that in case you serve your website using plain HTTP, Offen will not be able to use native cryptographic methods for encrypting usage data and will fall back to userland implementations instead. This approach is heavy and slow and is __not recommended__.

__Using SSL for your site will be benefitial regarding lots of other aspects as well.__ You can check the [LetsEncrypt website][lets-encrypt] for plenty of information on how to get free and robust SSL for any setup.

[lets-encrypt]: https://letsencrypt.org/
[secure-context]: https://developer.mozilla.org/en-US/docs/Web/Security/Secure_Contexts/features_restricted_to_secure_contexts

### Choosing a datastore

offen is expecting a relational datastore to be available for it to store event and account data. By default it will use a SQLite database that is simply stored on the host system.

In case you want to scale Offen or need more performance you might want to use a MySQL or Postgres database instead. See the configuration section below for how to configure dialect and database location.

### Transactional email

Offen can email you a link to reset your account's password in case you forgot it. The recommended way of doing so is configuring Offen with SMTP credentials (you might well be able to use your default mail setup here).

In case you do not configure this, Offen falls back to a local `sendmail` installation if found, yet it is very likely that these messages will never arrive at all due to system restrictions or third parties bouncing email sent using that channel.

## Using the `offen` binary

Offen is distributed as a single binary `offen` that you can download and deploy to basically any environment. Alternatively [offen/offen][] is available on Docker Hub and wraps the same command that is described here.

[offen/offen]: https://hub.docker.com/r/offen/offen

### Starting the application

Running `offen` without any arguments starts the actual application, listening to the port you configured. When deploying the application and exposing it to the internet, this will be the command you will be using.

It is also aliased as `offen serve`.

### Subcommands

#### `offen setup`

Offen writes data to a database. `offen setup` ensures the configured database is set up correctly and populated with seed data.

```
Usage of setup:
  -email string
        the email address used for login
  -envfile string
        the env file to use
  -forceid string
        force usage of given account id
  -name string
        the account name
  -password string
        the password used for login
  -populate
        in case required secrets are missing from the configuration, create and persist them in the target env file
  -source string
        the configuration file
  -stdin-password
        read password from stdin

```

In case the current runtime configuration is incomplete, the command will generate missing secrets and store them on the system so that they get picked up when the application is run the next time.

If you do not want to supply your root account's password in plaintext, you can use `-stdin-password` and either pipe your password:

```sh
cat pass.txt | ./offen setup -stdin-password ...
```

or have the command prompt for it:

```
$ ./offen setup -email you@domain.com -name test -stdin-password
INFO[0000] You can now enter your password:  
```

#### `offen secret`

Offen requires secret random values to be provided in its runtime configuration. `offen secret` can be used to generate Base64 encoded secrets of the requested length and count.

```
Usage of secret:
  -count int
        the number of secrets to generate (default 1)
  -length int
        the length in bytes (default 16)
```

The default length of 16 is a good default for the secrets required for configuring the application.

#### `offen version`

Running `offen version` prints information about the git revision the binary has been built from.

#### `offen demo`

`offen demo` starts a one-off demo instance that requires zero configuration. This is meant for anyone that wants to have a look at what Offen is offering but doesn't want to set up any configuration yet. Data is persisted in an in-memory database that will be deleted once the process is shut down.

---

### When run as a horizontally scaling service

These commands are only relevant when you plan to run offen as a horizontally scaling service, i.e. you might have multiple instances of the application writing to and reading from the same database.

#### `offen migrate`

Running `offen migrate` applies pending database migrations to the configured database. This is only necessary in case you have updated the binary installation and run it against the same database setup.

In case you have configured Offen to run as a single node setup (which is the default), this will automatically be run on application startup.

#### `offen expire`

Event data in Offen is expected to expire and be pruned after a defined timeframe (the default value is half a year). Running `offen expire` looks for events in the configured database that qualify for deletion and removes them. This is a destructive operation and cannot be undone.

In case you have configured Offen to run as a single node setup (which is the default), a job running this command will automatically be scheduled, so you will never need to run this yourself.

## Configuring the application at runtime

The main interface to configuring Offen at runtime is using your systems environment variables. All variables are following the pattern of `OFFEN_<scope>_<key>`, e.g. `OFFEN_SERVER_PORT`. In addition to setting variables in the environment Offen also allows for setting these values in [`env` files][dotenv].

[dotenv]: https://github.com/joho/godotenv

### Lookup order

#### On Linux and MacOS

In case the `-envfile` flag was supplied with a value when invoking a command, Offen will use this file. In case no such flag was given, Offen looks for files named `offen.env` in the following locations:

- In the current working directory
- In `~/.config`
- In `$XDG_CONFIG_HOME`
- In `/etc/offen`

#### On Windows

In case the `-envfile` flag was supplied with a value when invoking a command, Offen will use this file. In case no such flag was given, Offen expects a file named `offen.env` to be present in the current working directory.

### Configuration format

`env` files will specify the same keys the environment variables use, e.g.:

```
OFFEN_SERVER_PORT = "4000"
OFFEN_DATABASE_DIALECT = "sqlite3"
OFFEN_DATABASE_CONNECTIONSTRING = "/opt/offen/data/db.sqlite"
```

### Configuration options

The `SERVER` namespace collects settings that affect the behavior of the HTTP server that is serving the application.

#### `OFFEN_SERVER_PORT`

Defaults to `8080`.

The port the application listens on.

#### `OFFEN_SERVER_REVERSEPROXY`

Defaults to `false`.

If set to `true` the application will assume it is running behind a reverse proxy. This means it does not add caching or security related headers to any response. Logging requests to `stdout` is also disabled.

#### `OFFEN_SERVER_SSLCERTIFICATE`

In case you own a SSL certificate that is valid for the domain you are planning to serve your Offen instance from, you can pass the location of the certificate file using this variable. It also requires `OFFEN_SERVER_SSLKEY` to be set.

#### `OFFEN_SERVER_SSLKEY`

In case you own a SSL certificate that is valid for the domain you are planning to serve your Offen instance from, you can pass the location of the key file using this variable. It also requires `OFFEN_SERVER_SSLCERTIFICATE` to be set.

#### `OFFEN_SERVER_AUTOTLS`

In case you want Offen to automatically request a free SSL certifcate from LetsEncrypt you can use this parameter and assign the domain name (e.g. `offen.mydomain.org`) you are planning to serve Offen from. This will have the application automatically handle certificate issuing and renewal.

#### `OFFEN_SERVER_CERTFICATECACHE`

Defaults to `/var/www/.cache`

When using the AutoTLS feature, this sets the location where Offen will be caching certificates.

---

The `DATABASE` namespace collects settings regarding the connected persistence layer. If you do not configure any of these, Offen will be able to start, but data will not persist as it will be saved into a local temporary database.

#### `OFFEN_DATABASE_DIALECT`

Defaults to `sqlite3`.

The SQL dialect to use. Supported options are `sqlite3`, `postgres` or `mysql`.

#### `OFFEN_DATABASE_CONNECTIONSTRING`

Defaults to `/tmp/offen.db`

The connection string or location of the database. For `sqlite3` this will be the location of the database file, for other dialects, it will be the URL the database is located at, including credentials needed to access it.

__Heads up:__ Using the default value will mean all data is lost at the next system restart, so you will likely not want to use the default for purposes other than testing.

---

The `APP` namespace affects how the application will behave.

#### `OFFEN_APP_DEVELOPMENT`

Defaults to `false`.

If set to `true` the application assumes it is running in development mode, which will add verbose logging and disable production specific optimizations.

#### `OFFEN_APP_EVENTRETENTIONPERIOD`

Defaults to `4464h`.

This value specifies how long events are kept before being deleted. It also determines the expiry date of the user cookie that is used to enable users to access their data. The value is expected to be specified as a valid [Golang duration string][go-duration]. Valid time units are "ns", "us" (or "µs"), "ms", "s", "m", "h".

[go-duration]: https://golang.org/pkg/time/#ParseDuration


#### `OFFEN_APP_LOCALE`

Defaults to `en`.

The locale the application will use when displaying user facing text. Right now, only `en` is supported. In case you want to contribute to Offen by adding a new locale, we'd love to hear from you.

#### `OFFEN_APP_LOGLEVEL`

Defaults to `info`.

Specifies the application's log level. Possible values are `debug`, `info`, `warn`, `error`. If you use a level higher than `info`, access logging - which is happening at `info` level - will be suppressed.

#### `OFFEN_APP_SINGLENODE`

Defaults to `true`.

In case you want to run Offen as a horizontally scaling service, you can set this value to `true`. This will disable all cron jobs and similar that handle automated database migration and event expiration.

---

The `SECRETS` namespace collects secrets used for signing cookies and hashing account data. All of the values are required to be populated.

#### `OFFEN_SECRETS_COOKIEEXCHANGE`

No default value.

A Base64 encoded secret that is used for signing cookies. Ideally, it is of 16 bytes length. Changing this value during the lifecycle of the application means all currently active account user sessions are invalidated and users would have to log in again.

#### `OFFEN_SECRETS_EMAILSALT`

No default value.

Offen does not store Email addresses in plain text, but in a hashed form. This salt is used for hashing addresses. Ideally, it is of 16 bytes length. This value is not expected to change during the lifecycle of an Offen instance. Changing it would mean all existing user accounts **cannot log in anymore**.

---

`SMTP` is a namespace used for configuring how transactional email is being sent. If any of these values is missing, Offen will fallback to using local `sendmail` which will likely be unreliable, so configuring these values is recommended.

#### `OFFEN_SMTP_USER`

No default value.

The SMTP user name used when sending transactional email.

#### `OFFEN_SMTP_PASSWORD`

No default value.

The SMTP user name used when sending transactional email.

#### `OFFEN_SMTP_HOST`

No default value.

The SMTP hostname used when sending transactional email.

#### `OFFEN_SMTP_PORT`

Default value `587`.

The SMTP port used when sending transactional email.

## Embedding the Offen script

Each page that is expected to be included in the statistics requires to load the Offen script. The script needs to be configured with the Account Id you want to use for that page.

The script is served from `https://<your-installations-domain>/script.js` and can be included in any portion of your document, for example as portion of the document's `<head>`:

```html
<script src="https://<your-installations-domain>/script.js" data-account-id="<your-account-id>"></script>
```

Your account ID can be found when you log in to the Auditorium and select the account you want use.


