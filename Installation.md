## Settings

The default Django settings module for this application is `hacktheback.settings`. You shouldn't modify this module directly. Instead, it is recommended that you configure your application through environment variables.

### Environment Variables

The project uses [`Django-environ`](https://django-environ.readthedocs.io/en/latest/) to load environment variables and cast them accordingly to update settings. Learn how to format environment variables of varying types in the [`Django-environ` docs](https://django-environ.readthedocs.io/en/latest/#supported-types).

- **`SITE_NAME`** _(default: `"Hack the Back"`)_
  - **Description**: The desired title of your application. This will be used in the email template context.
  - **Type**: `str`
- **`DEBUG`** _(default: `True`)_
  - **Description** (from [Django docs](https://docs.djangoproject.com/en/3.2/ref/settings/#debug)): A boolean that turns on/off debug mode.
  - **Type**: `bool`
  - **Warning**: Never deploy a site into production with `DEBUG` turned on.
- **`DEBUG_AS_PRODUCTION`** _(default: `False`)_
  - **Description**: If `DEBUG=True`, then this environment variable should be considered. A boolean that turns on/off debug mode as if were a production environment. If this is turned off, then `sqlite3` is used as the database and emails are sent to standard output.
  - **Type**: `bool`
- **`SECRET_KEY`**
  - **Description** (from [Django docs](https://docs.djangoproject.com/en/3.2/ref/settings/#std:setting-SECRET_KEY)): A secret key for a particular Django installation. This is used to provide cryptographic signing, and should be set to a unique, unpredictable value.
  - **Type**: `str`
  - **Warning**: Keep the secret key used in production a secret!
- **`ALLOWED_HOSTS`** _(default: `["localhost", "127.0.0.1"]`)_
  - **Description** (from [Django docs](https://docs.djangoproject.com/en/3.2/ref/settings/#allowed-hosts)): A list of strings representing the host/domain names that this Django site can serve. This is a security measure to prevent HTTP Host header attacks, which are possible even under many seemingly-safe web server configurations.
  - **Type**: `list (FOO=a,b,c)`
- **`DATABASE_URL`**
  - **Description**: The URL of the database server. It is recommended that you use a PostgreSQL database that has a URL starting with `postgres://`, `pgsql://`, `psql://` or `postgresql://`.
  - **Type**: `str`
  - **Required when** `(DEBUG=True and DEBUG_AS_PRODUCTION=True) or DEBUG=False`
  - **Warning**: In order to use unsafe characters you have to encode with `urllib.parse.encode` before you set it into the environment.
- **`EMAIL_URL`**
  - **Description**: The URL of the SMTP server.
  - **Type**: `str`
  - **Required when** `(DEBUG=True and DEBUG_AS_PRODUCTION=True) or DEBUG=False`
  - **Warning**: In order to use unsafe characters you have to encode with `urllib.parse.encode` before you set it into the environment.
- **`STATIC_URL`** _(default: `/static/`)_
  - **Description** (from [Django docs](https://docs.djangoproject.com/en/3.2/ref/settings/#std:setting-STATIC_URL)): URL to use when referring to static files located in STATIC_ROOT.
  - **Type**: `str`
  - **Warning**: In order to use unsafe characters you have to encode with `urllib.parse.encode` before you set it into the environment.
- **`JWT_EXPIRATION_DELTA`** _(default: `60 * 5` or 5 minutes)_
  - **Description**: The number of seconds between the time a JWT is issued (for auth) and when it expires.
  - **Type**: `int`
- **`JWT_REFRESH_EXPIRATION_DELTA`** _(default: `60 * 60 * 24 * 7` or 7 days)_
  - **Description**: The number of seconds between the time a JWT is first issued (for auth) and when a JWT can no longer be refreshed.
  - **Type**: `int`
- **`JWT_AUTH_HEADER_PREFIX`** _(default: `JWT`)_
  - **Description**: Authorization header prefix.
  - **Type**: `str`
- **TODO: Auth settings**