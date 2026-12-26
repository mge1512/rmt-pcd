# rmt-server

## META
Deployment:   backend-service
Version:      4.17.0
Spec-Schema:  0.4.0
Author:       SUSE LLC
License:      GPL-2.0-or-later
Verification: none
Safety-Level: QM

This specification describes rmt-server, the server of the Repository
Mirroring Tool (RMT). RMT is a registration proxy for the SUSE Customer
Center (SCC) and a mirror for package repositories. A client system in a
private network registers with RMT in place of SCC, and it gets its
packages from the mirror of RMT.

rmt-server answers the HTTP requests of the client systems. The clients
are registration tools such as SUSEConnect, installers, and the package
manager zypper. The server reads and writes one database. The database
is a MariaDB, a PostgreSQL or an SQLite 3 database. The command line
tool rmt-cli works with the same database: it gets the products,
repositories and subscriptions from SCC, and it mirrors the repositories.
rmt-cli has its own specification, `rmt-cli.spec.md`. The server itself
sends no request to SCC and to no other host.

Origin. This specification was derived from the source of RMT 3.2.0
(https://github.com/SUSE/rmt, commit
5a85cb34d5f528058a390375e5344d982caf683f of 2026-12-22). That commit is
on the branch `main`, 251 commits after the tag `v3.2.0` of 2026-09-29.
Its source has the version number 3.2.0, and its package change log has
the entry `Version 3.3 (unreleased)`. In this specification, `RMT 3.2.0`
means that commit. The license and the author are those of that source.
The source names its contributors in its file CONTRIBUTORS.

Scope. This Version covers the core of the server:

- the registration API
- the service index for zypper
- the health check, the static files and the metrics
- the maintenance of the database

It does not cover the eight public cloud plug-ins of RMT 3.2.0:

- instance verification
- SCC proxy
- registration sharing
- registry authentication
- zypper authentication
- strict authentication
- the SCC API for SUSE Manager
- data export

It also does not cover what only these plug-ins use. That is the
configuration sections `regsharing`, `registry` and `redis`, the
background worker, and its key-value store.

This specification differs from RMT 3.2.0 in these points:

1. The server writes no password, no registration code and no system
   token into its log. RMT 3.2.0 writes the password and the
   registration code when an authentication fails. It writes the
   registration code and the system token when an authentication
   succeeds. The server writes these log lines without the values.
2. A system that is announced without hardware information gets an empty
   JSON object as its system information. RMT 3.2.0 stores the JSON value
   `null`, and a later request of that system then fails.
3. The maintenance work has command words of the server binary:
   `database-setup`, `cleanup-uptime-tracking` and `cleanup-profiles`.
   RMT 3.2.0 runs them through the task runner of its framework.
4. The server takes the path of the configuration file and its listen
   address as arguments. RMT 3.2.0 takes the host of the listen address
   as an option of its start command. The server reads the environment
   variables PORT and LOG_TO_JOURNALD as RMT 3.2.0 does. A value of PORT
   that is no port number is an error. RMT 3.2.0 then listens on a port
   that the operating system selects. The argument `public` and the
   environment variable RMT_TEST_ROOT are new. A test uses them to move
   the directory of the static files and the configuration file (see
   load-configuration).
5. The check for required parameters reads the parameters of the request
   only. RMT 3.2.0 also looks into a parameter with the name `payload`.
6. The message for extensions that cannot be migrated separates its
   commands with a line break. RMT 3.2.0 writes the two characters `\n`
   there.
7. The database can be a MariaDB, a PostgreSQL or an SQLite 3 database
   (see INTERFACES). RMT 3.2.0 supports MariaDB. Its use with another
   adapter is an experiment, and its units need the unit of the MariaDB
   server. The units of this specification want the units of a MariaDB
   server and of a PostgreSQL server, and they start without them (see
   DEPLOYMENT).
8. The server does not export metrics. The behavior export-metrics is a
   TODO for a later Version. RMT 3.2.0 exports metrics when
   `scc.metrics.enabled` is true.
9. The server compares the password of a System exactly. RMT 3.2.0
   ignores the case of the letters A to Z in the password, because its
   database compares text that way.
10. The settings `database.port` and `database.socket` are new (see
    INTERFACES). RMT 3.2.0 does not read them. It reaches a MariaDB
    server on `localhost` through the socket file and every other
    server at the port 3306.
11. `database-setup` creates the tables of a new database directly and
    records all 41 schema versions. RMT 3.2.0 applies its 41 schema
    steps to a new database, one after the other. `database-setup`
    ends with an error when the database has a schema version that it
    does not know. RMT 3.2.0 ignores such a version. `database-setup`
    prints one line for each applied step. RMT 3.2.0 prints the output
    of its framework. In schema step 14, an existing friendly_id that
    starts with the new id and a `-` and does not end with a number is
    ignored. RMT 3.2.0 stops there with an internal error.
12. The command `database-copy` is new. It copies the rows of all
    tables into a new database, also into one of another engine. RMT
    3.2.0 has no command for this.

## TYPES

```
Timestamp := string
// A point in time. The database has it in UTC. In JSON it is written in
// the form YYYY-MM-DDTHH:MM:SS.sssZ.

ProductType := base | module | extension | SaaS

PathKind := online | offline
// The kind of a migration path. The database has 0 for online and 1 for
// offline. An online path is a migration of a running system. An offline
// path needs an installation medium.

ProxyMode := not_applicable | payg | byos | hybrid
// The database has 0, 1, 2 and 3. A system outside a public cloud has
// not_applicable. Only the public cloud plug-ins of RMT set another value.

SubscriptionKind := test | full | evaluation | oem | internal | partner

SubscriptionStatus := EXPIRED | ACTIVE | NOTACTIVATED

Product := {
  id:                integer,         // the id that SCC gives the product
  identifier:        string or none,  // for example "SLES"
  version:           string or none,  // for example "15.6"
  arch:              string or none,  // for example "x86_64"; "unknown" for a product without an architecture
  name:              string or none,
  friendly_version:  string or none,  // for example "15 SP6"
  release_type:      string or none,
  release_stage:     string or none,  // for example "released", "beta", "alpha"
  product_type:      ProductType or none,
  product_class:     string or none,
  former_identifier: string or none,
  shortname:         string or none,
  cpe:               string or none,
  description:       string or none,
  eula_url:          string or none,
  free:              boolean or none
}
// Table products.

ProductExtension := {
  id:              integer,
  product_id:      integer,          // the product that the extension extends directly
  extension_id:    integer,          // the extension, a Product
  root_product_id: integer,          // the base product at the top of this tree
  recommended:     boolean or none,
  migration_extra: boolean           // default false
}
// Table products_extensions. One row says: under the root product, the
// extension is available on top of the product. The three ids together
// are unique.

ProductPredecessor := {
  id:             integer,
  product_id:     integer,           // the newer product
  predecessor_id: integer,           // the product that can migrate to it
  kind:           PathKind           // default online
}
// Table product_predecessors. The pair of ids is unique.

Service := {
  id:         integer,
  product_id: integer,               // unique: a product has at most one service
  created_at: Timestamp,
  updated_at: Timestamp
}
// Table services. A service is the set of repositories of one product.
// Client systems activate services. The id of a new service is the id of
// its product, when no other service has that id.

Repository := {
  id:                integer,
  scc_id:            integer or none, // the id at SCC, unique; none for a custom repository
  friendly_id:       string or none,  // unique; the id that rmt-cli shows and takes
  name:              string,
  description:       string or none,
  external_url:      string,          // unique; where the repository is mirrored from, without a query
  auth_token:        string or none,  // the query that SCC gave for the external_url
  local_path:        string,          // at most 512 characters; path below the mirror directory, and below /repo in a URL
  enabled:           boolean,         // default false; true: clients enable the repository by default ("mandatory")
  autorefresh:       boolean,         // default true
  installer_updates: boolean,         // default false
  mirroring_enabled: boolean,         // default false; true: rmt-cli mirrors the repository
  last_mirrored_at:  Timestamp or none
}
// Table repositories.

RepositoryService := {
  id:            integer,
  repository_id: integer,
  service_id:    integer
}
// Table repositories_services. The pair of ids is unique.

Subscription := {
  id:            integer,             // the id that SCC gives the subscription
  regcode:       string,
  name:          string,
  kind:          SubscriptionKind,
  status:        SubscriptionStatus,
  starts_at:     Timestamp or none,
  expires_at:    Timestamp or none,
  system_limit:  integer,
  systems_count: integer,
  virtual_count: integer or none,
  created_at:    Timestamp,
  updated_at:    Timestamp
}
// Table subscriptions.

SubscriptionProductClass := {
  id:              integer,
  subscription_id: integer,
  product_class:   string
}
// Table subscription_product_classes. The pair is unique. A subscription
// covers every Product whose product_class is one of its classes.

System := {
  id:                 integer,
  login:              string or none,
  password:           string or none,
  system_token:       string or none,
  hostname:           string or none,
  system_information: string or none, // a JSON object as text; the database rejects text that is not JSON
  instance_data:      string or none, // used by the public cloud plug-ins only
  proxy_byos_mode:    ProxyMode,      // default not_applicable
  pubcloud_reg_code:  string or none, // used by the public cloud plug-ins only
  registered_at:      Timestamp or none,
  last_seen_at:       Timestamp or none,
  scc_registered_at:  Timestamp or none, // when the system was last sent to SCC completely; none: send it completely
  scc_system_id:      integer or none,   // the id of the system at SCC
  created_at:         Timestamp,
  updated_at:         Timestamp
}
// Table systems. A registered client system. The three values login,
// password and system_token together are unique. Several systems can have
// one login and one password, for example clones of one machine. Their
// system tokens make them different.

Activation := {
  id:              integer,
  system_id:       integer,
  service_id:      integer,
  subscription_id: integer or none,
  created_at:      Timestamp,
  updated_at:      Timestamp
}
// Table activations. One row says: the system has activated the product
// of the service. The pair system_id and service_id is unique.

Profile := {
  id:             integer,
  profile_type:   string,
  identifier:     string,
  data:           string,             // JSON text
  last_synced_at: Timestamp or none,
  created_at:     Timestamp,
  updated_at:     Timestamp
}
// Table profiles. A block of data that many systems can share, for
// example a list of installed packages. The client gives the type and
// the identifier. The pair is unique.

SystemProfile := {
  id:         integer,
  system_id:  integer,
  profile_id: integer,
  created_at: Timestamp,
  updated_at: Timestamp
}
// Table system_profiles. The pair of ids is unique.

SystemUptime := {
  id:              integer,
  system_id:       integer,
  online_at_day:   string,            // a date, YYYY-MM-DD
  online_at_hours: string,            // 24 characters, one per hour of the day: "1" online, "0" not
  created_at:      Timestamp,
  updated_at:      Timestamp
}
// Table system_uptimes. The pair system_id and online_at_day is unique.

DeregisteredSystem := {
  id:            integer,
  scc_system_id: integer,             // unique
  created_at:    Timestamp,
  updated_at:    Timestamp
}
// Table deregistered_systems. A system that was removed here and that SCC
// still has. rmt-cli tells SCC and then deletes the row.

DownloadedFile := {
  id:            integer,
  local_path:    string or none,      // unique; at most 512 characters; absolute path of a mirrored file
  checksum_type: string or none,
  checksum:      string or none,
  file_size:     integer or none
}
// Table downloaded_files. rmt-cli records the package files that it
// mirrored, so that it can find a file with the same checksum again.

DatabaseAdapter := mysql2 | postgresql | sqlite3
// The engine of the database. mysql2 is MariaDB, postgresql is PostgreSQL
// and sqlite3 is SQLite 3.

DatabaseSettings := {
  adapter:  DatabaseAdapter,          // default mysql2
  host:     string,                   // default "localhost"; not used with sqlite3
  port:     integer or none,          // optional; the TCP port of the database server; not used with sqlite3
  socket:   string or none,           // optional; with mysql2 the path of the socket file of a server on the same host
  database: string,                   // the name of the database; with sqlite3 the absolute path of the database file
  username: string or none,           // not used with sqlite3
  password: string or none,           // not used with sqlite3
  encoding: string,                   // default "utf8"; not used with sqlite3
  timeout:  integer,                  // default 5000; with sqlite3 the milliseconds that a write waits for another writer
  pool:     integer                   // default 5; most connections that one process opens
}
// INTERFACES says how host, port and socket select the connection to a
// database server.

MetricsSettings := {
  enabled:  boolean,                  // default false
  job_name: string                    // default "rmt"
}

SccSettings := {
  host:         string,               // default "https://scc.suse.com/connect"
  username:     string or none,       // the organization credentials
  password:     string or none,
  sync_systems: boolean,              // default true
  metrics:      MetricsSettings
}

MirroringSettings := {
  mirror_drpm:         boolean,       // default true
  mirror_src:          boolean,       // default false
  revalidate_repodata: boolean,       // default true
  verify_checksums:    boolean,       // default false
  dedup_method:        string,        // "hardlink" or "copy"; default "hardlink"
  redirect_repo_hosts: list of string or none
}

HttpClientSettings := {
  verbose:         boolean,           // default false
  proxy:           string or none,
  proxy_auth:      string or none,    // none, basic, digest, gssnegotiate, ntlm or digest_ie
  proxy_user:      string or none,
  proxy_password:  string or none,
  low_speed_limit: integer,           // default 512, bytes per second
  low_speed_time:  integer            // default 120, seconds
}

LogSettings := {
  rails: string,                      // the log level of rmt-server
  cli:   string                       // the log level of rmt-cli
}

WebServerSettings := {
  min_threads: integer,               // default 5
  max_threads: integer,               // default 5
  workers:     integer                // default 2
}

ConnectApiSettings := {
  disable_system_tokens: boolean      // default false
}

Configuration := {
  database:    DatabaseSettings,
  scc:         SccSettings,
  mirroring:   MirroringSettings,
  http_client: HttpClientSettings,
  log_level:   LogSettings,
  web_server:  WebServerSettings,
  connect_api: ConnectApiSettings
}
// The content of the configuration file /etc/rmt.conf. rmt-server and
// rmt-cli read the same file (see load-configuration).

ApiVersion := v3 | v4
// The version of the registration API that a request asks for (see
// route-request).

Credentials := { login: string, password: string }
// The login and the password of a System, from HTTP Basic authentication.

ProductQuery := {
  identifier:   string,
  version:      string,
  arch:         string or none,
  release_type: string or none
}
// How a client names a product.

ProfileInput := {
  identifier: string or none,
  data:       string or none
}
// One profile of a request. data stands for any JSON value. A profile is
// complete when it has an identifier that is not empty and the member
// data. It is incomplete when it has such an identifier and no member
// data. It is invalid when it has no identifier or an empty one.

SystemResponse := {
  id:           integer,
  login:        string,
  password:     string,
  last_seen_at: Timestamp or none
}

RepositoryResponse := {
  id:          integer,              // Repository.id
  name:        string,
  url:         string,               // see render-product
  description: string or none,
  enabled:     boolean,
  autorefresh: boolean
}

ProductResponse := {
  id:                integer,
  name:              string or none,
  identifier:        string or none,
  former_identifier: string or none,
  version:           string or none,
  release_type:      string or none,
  release_stage:     string or none,
  arch:              string or none,  // none when Product.arch is "unknown"
  friendly_name:     string,
  product_class:     string or none,
  cpe:               string or none,
  free:              boolean,         // always true (see render-product)
  description:       string or none,
  eula_url:          string,
  repositories:      list of RepositoryResponse,
  product_type:      string,
  extensions:        list of ProductResponse,
  recommended:       boolean,
  available:         boolean
}

ServiceResponse := {
  id:                     integer,
  name:                   string,
  url:                    string,
  obsoleted_service_name: string,
  product:                ProductResponse
}

ActivationResponse := {
  id:         integer,
  system_id:  integer,
  regcode:    string or none,
  name:       string or none,
  status:     string or none,
  starts_at:  Timestamp or none,
  expires_at: Timestamp or none,
  type:       string or none,
  service:    ServiceResponse
}
// regcode, name, status, starts_at, expires_at and type come from the
// Subscription of the Activation. type is its kind. All six are none
// when the Activation has no Subscription.

UpgradePathItem := {
  friendly_name: string,
  shortname:     string,              // empty text when the Product has none
  identifier:    string or none,
  version:       string or none,
  arch:          string or none,
  release_type:  string or none,
  base:          boolean,             // true when product_type is base
  product_type:  string or none,
  free:          boolean or none,     // Product.free as it is
  release_stage: string or none,
  available:     boolean
}

ErrorBody := {
  type:            string,            // always "error"
  error:           string,
  localized_error: string             // the same text as error
}

ServerArguments := {
  command: string,                    // serve, database-setup, database-copy, cleanup-uptime-tracking or cleanup-profiles
  config:  string or none,            // the configuration file; without it the default path of load-configuration
  listen:  string or none,            // for serve only; without it: 127.0.0.1 and the port of the variable PORT, or 4224
  public:  string or none,            // for serve only; the PublicDirectory; without it its default path
  from:    string or none             // for database-copy only, and required there; the configuration file of the source
}
```

A record type of the first part of this section is one table of the
database. The names of the fields are the names of the columns. A
database that RMT 3.2.0 made also has the tables `hw_infos` and
`ar_internal_metadata`. Only the schema steps of database-setup use
`hw_infos`. No behavior uses `ar_internal_metadata`.

Terms that the behaviors use:

- The product string of a Product is `identifier/version/arch`.
- The friendly name of a Product has its name, its friendly_version, its
  release_type and its arch, in this order, with one space between them.
  A value that is none is left out. The arch is left out when it is
  `unknown`.
- The service name of a Service has the name, the release_type and the
  arch of its Product, joined in the same way. Then every space becomes
  `_`. Example: `Test_Server_x86_64`.
- The version variants of a version text are the text itself, and the
  text with every `-` replaced by `.` and without a final `.0`. The
  variants of `15-0` are `15-0` and `15`. The variants of `15.6` are
  `15.6` only.
- A Repository is mandatory when enabled is true. It is fully mirrored
  when mirroring_enabled is true and last_mirrored_at has a value.
- A Product is available when all its mandatory repositories have
  mirroring_enabled true. A Product without mandatory repositories is
  available when it has repositories and all of them have
  mirroring_enabled true. A Product without repositories is not
  available.
- The repositories of a Product are the repositories of its Service.
- The bases of a Product E are the products P with a ProductExtension
  row (product P, extension E). Its root products are the products R with
  a row (extension E, root R). The extensions of a Product P under a
  root R are the products E with the row (P, E, R).
- The predecessors of a Product are the products of its
  ProductPredecessor rows. The successors of a Product P are the products
  that have P as a predecessor.
- The products of a System are the products of the services of its
  activations.
- The products of a Subscription are the products whose product_class is
  one of the classes of the Subscription.
- A Subscription is expired when expires_at has a value that is before
  the start of the current day.
- The base address of a request is its scheme, its host and its port,
  for example `https://rmt.example.com`. Behind the reverse proxy the
  scheme comes from the header `X-Forwarded-Proto` and the host from the
  header `Host`. The port is left out when it is the default port of the
  scheme.

## INTERFACES

```
Database {
  // The database that Configuration.database names. Its engine is
  // MariaDB, PostgreSQL or SQLite 3. It has the tables of TYPES, with
  // their unique keys. database-copy works with two databases: the
  // database of the Configuration and the database of a second
  // configuration file.
  required-methods:
    Read(table, condition) -> rows | DatabaseFailure
    Write(table, change) -> none | UniqueViolation | DatabaseFailure
    InTransaction(steps) -> result | DatabaseFailure
        Every change of the steps takes effect, or none does.
    ReadSnapshot(steps) -> result | DatabaseFailure
        Every Read of the steps sees the database as it was at the
        start of the steps. A change that another process makes later
        is not visible.
    LockRow(table, id) -> row | NotFound | DatabaseFailure
        Inside a transaction. No other transaction changes or deletes the
        row before this transaction ends.
    CreateDatabase() -> none | DatabaseFailure
        MariaDB and PostgreSQL: creates the database on the server.
        SQLite 3: creates the database file.
    SchemaVersions() -> list of string | DatabaseFailure
        The values of the column version of the table
        schema_migrations. Without that table the list is empty.
    AcquireSetupLock() -> acquired | busy | DatabaseFailure
        The setup lock of database-setup. It belongs to the process.
        It does not wait.
    ReleaseSetupLock() -> none | DatabaseFailure
    AcquireLock(name, seconds) -> acquired | busy | DatabaseFailure
        The command lock of rmt-cli. It belongs to the process. It
        waits up to the given number of seconds while another process
        has the lock of this name.
    ReleaseLock(name) -> none | DatabaseFailure

  implementations-required:
    production:  one of three engines, by Configuration.database.adapter:
                 a MariaDB server, a PostgreSQL server, or an SQLite 3
                 database file
    test-double: a database of each of the three engines, with the same
                 tables, that a test creates empty and removes afterwards
}
```

The engines. `database.adapter` of the Configuration selects one of
three engines:

| adapter | Engine | The database | Settings of `database` in use |
|---|---|---|---|
| `mysql2` | MariaDB | a database on a MariaDB server, reached with the MySQL protocol | host, port, socket, database, username, password, encoding, pool |
| `postgresql` | PostgreSQL | a database on a PostgreSQL server | host, port, database, username, password, encoding, pool |
| `sqlite3` | SQLite 3 | one file on the host of RMT. `database.database` is its absolute path. | database, timeout, pool |

`database.host`, `database.port` and `database.socket` select the
connection to a database server:

| adapter | Settings | The connection |
|---|---|---|
| `mysql2` | `host` is `localhost`, and `port` has no value | The socket file of a MariaDB server on the same host. Its path is `socket`. Without `socket` it is `/run/mysql/mysql.sock`. RMT 3.2.0 connects this way. |
| `mysql2` | every other case | TCP to `host` at `port`. Without `port` it is the port 3306. `socket` is not used. |
| `postgresql` | `host` starts with `/` | The socket of a PostgreSQL server on the same host. `host` is the directory of the socket file. The name of the file is `.s.PGSQL.` followed by `port`. Without `port` it is `.s.PGSQL.5432`. |
| `postgresql` | every other case, also with the host `localhost` | TCP to `host` at `port`. Without `port` it is the port 5432. |

RMT 3.2.0 does not read `database.port` and `database.socket`.

Every behavior of this specification has the same result with each
engine. The engines do not agree by themselves in the points below.
The server makes sure that these rules apply with each engine:

1. Text comparison. A comparison of text in the database ignores the
   case of the letters A to Z. This applies to a lookup by a text
   value, to a unique key, to a test for "contains" or "starts with",
   and to an ordering. The lookups of this specification are by login,
   by registration code, by product identifier, and by profile type and
   identifier. MariaDB does this with the collations of the tables of
   RMT 3.2.0. How other letters compare, and how spaces at the end of a
   text compare, is not defined.
   Two comparisons are exact, character by character: the comparison
   of the password and the comparison of the system token of a System
   in authenticate-system. The unique key of login, password and
   system_token of the table systems is not exact. It ignores the case
   of the letters A to Z in all three values.
2. Ordering. An ordering by a column puts the rows without a value
   first.
3. Timestamps. The database keeps a Timestamp in UTC, with whole
   seconds. The fraction of a second is cut off.
4. New ids. A row that is created without an id gets an id that is
   higher than every id of its table. This also applies after rows
   were created with given ids.
5. JSON. The database rejects a value of `system_information` that is
   not JSON text.
6. Unique keys. A Write that breaks a unique key gives UniqueViolation,
   and the transaction around it goes on.
7. One writer with SQLite 3. A transaction that writes waits for
   another writer, also for one in another process. After
   `database.timeout` milliseconds it ends with a DatabaseFailure. A
   read does not wait for a writer. rmt-server and rmt-cli therefore
   work on one database file at the same time.
8. Row locks. LockRow keeps other writers away from the row until the
   transaction ends. With SQLite 3 it keeps them away from the whole
   database.
9. The setup lock. AcquireSetupLock gives the lock to one process at a
   time, among all processes that use the same database. The lock ends
   when the process ends, also after a crash.
   a. MariaDB: a named lock of the database server. Its name is a
      decimal number: 2053462845 times the CRC-32 checksum of the name
      of the database. This is the CRC-32 of gzip. For the database
      `rmt` the name is `1621337978320771095`. RMT 3.2.0 takes the same
      lock for its schema steps.
   b. PostgreSQL: an advisory lock of the session, in the database. It
      is not the command lock of rmt-cli.
   c. SQLite 3: an exclusive lock of the operating system on the file
      `<database file>.setup.lock`.
10. The command lock. rmt-cli takes it for its commands that change
    much data (see the specification of rmt-cli), and database-copy
    takes it. AcquireLock gives the lock to one process at a time. The
    lock ends when the process ends, also after a crash.
    a. MariaDB: the named lock `rmt-cli` of the database server, as in
       RMT 3.2.0. It is one lock for all databases of that server. When
       the source and the target of database-copy are on the same
       server, the command takes the lock once.
    b. PostgreSQL: an advisory lock of the session, in the database.
    c. SQLite 3: an exclusive lock of the operating system on the file
       `<database file>.lock`.

The database deletes dependent rows itself, with each engine:

| When this row is deleted | The database also deletes |
|---|---|
| a System | its Activation rows |
| a Service | its Activation rows and its RepositoryService rows |
| a Repository | its RepositoryService rows |
| a Product | the ProductExtension rows that have it as product or as extension, and the ProductPredecessor rows that have it as the newer product |
| a Subscription | its SubscriptionProductClass rows |

rmt-server and rmt-cli must use the same engine and the same database.
With SQLite 3 they run on the same host, and the database file is on a
local file system.

The command database-copy moves the data of a database to another
engine or to another database server (see database-copy).

```
Clock {
  required-methods:
    Now() -> Timestamp
  implementations-required:
    production:  the clock of the host
    test-double: a clock that a test sets
}

RandomSource {
  required-methods:
    NewUuid() -> string
        A random UUID of version 4 in the form
        xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx, from a source that is
        suitable for secrets.
  implementations-required:
    production:  the random source of the operating system
    test-double: a source that returns the values that a test gives
}

PublicDirectory {
  // The directory with the files that clients download. It is the
  // directory of the argument `public`. Without the argument it is
  // /usr/share/rmt/public, with the test directory in front when
  // RMT_TEST_ROOT applies (see load-configuration). It has the mirror
  // directory `repo`, the directory `suma` and the directory `tools`.
  // rmt-cli writes the first two. The server only reads.
  required-methods:
    ReadFile(path) -> content | NotFound
  implementations-required:
    production:  the file system of the host
    test-double: a temporary directory that the argument `public` names
}
```

The reverse proxy. Clients do not connect to rmt-server directly. A
reverse proxy on the same host accepts their connections on port 80 and
on port 443 with TLS. It answers a request for a file below the
PublicDirectory itself, and for a directory below `/repo`, `/tools` and
`/suma` it answers with a list of the entries. It answers `/rmt.crt` with
the certificate of the certificate authority that signed its server
certificate. It passes every other request to rmt-server, and it adds the
headers `Host`, `X-Forwarded-Proto`, `X-Forwarded-For` and `X-Real-IP`.
It waits up to 600 seconds for the answer. The package of RMT 3.2.0 has
the configuration for nginx. The reverse proxy is not part of this
specification, and the server works without it.

## BEHAVIOR: announce-system
Constraint: required

`POST /connect/subscriptions/systems`. A client announces itself. The
server creates a System and returns its credentials. The request needs no
authentication.

INPUTS:
```
hostname:        string or none
hwinfo:          a JSON object or none    // hardware and software information of the client
system_profiles: map of profile type to ProfileInput, or none
```

OUTPUTS:
```
status 201, body: SystemResponse
header X-System-Profiles-Action: clear-cache   // only as steps 3 and 4 say
```

PRECONDITIONS:
- the request was routed by route-request

STEPS:
1. Make a login: the text `SCC_` and the 32 hexadecimal digits of
   NewUuid() without its `-` characters. While a System has this login,
   make another one.
2. Make a password: the first 16 hexadecimal digits of another NewUuid()
   without its `-` characters.
3. Create a System with this login and password. hostname is the
   parameter. system_information is the JSON text of hwinfo, and `{}`
   when the request has no hwinfo. registered_at and last_seen_at are
   Now().
4. If the request has system_profiles, sort them into complete,
   incomplete and invalid profiles, as ProfileInput says. If there is an
   incomplete or an invalid profile, set the response header
   `X-System-Profiles-Action` to `clear-cache`.
5. If there is a complete profile, run store-profiles for the System
   with the complete profiles. On a failure of store-profiles, write a
   warning to the log, set the same response header, and continue.
6. Write `System '<hostname>' announced` to the log, level info.
7. Answer with the status 201 and the SystemResponse of the System.

POSTCONDITIONS:
- one System more exists, without activations
- the login of the new System is the login of no other System

ERRORS:
- none of its own. error-response says what the server answers when the
  database fails.

## BEHAVIOR: update-system
Constraint: required

`PUT /connect/systems`. A client sends its current host name, hardware
information, uptime and profiles. Clients also call it at regular
intervals to show that they are in use.

INPUTS:
```
credentials:     Credentials
hostname:        string or none
hwinfo:          a JSON object or none
online_at:       list of string, or none  // each: YYYY-MM-DD, ":", 24 characters "0" or "1"
system_profiles: map of profile type to ProfileInput, or none
```

OUTPUTS:
```
status 204, no body
header System-Token                              // as refresh-system-token says
header X-System-Profiles-Action: clear-cache     // only as step 4 says
```

PRECONDITIONS:
- the request was routed by route-request

STEPS:
1. Run authenticate-system; on failure → the error of
   authenticate-system.
2. In one transaction of the database:
   a. LockRow(systems, the id of the System); on NotFound →
      invalid_credentials. The System was deregistered by another
      request in the meantime. Write
      `System '<login>' was deregistered while its update was in flight`
      to the log, level info.
   b. For each text of online_at: split it at `:`. With exactly two
      parts, the first is a day and the second its hours. Create the
      SystemUptime of the System for that day, or replace its
      online_at_hours. With another number of parts, write
      `Uptime data is malformed '<text>'` to the log, level error, and
      continue.
   c. Set hostname to the parameter. Without the parameter the hostname
      becomes none.
   d. Add every member of hwinfo to the JSON object of
      system_information. A member with the same name is replaced.
   e. Set scc_registered_at to none and save the System. Write
      `Updated system information for host '<hostname>'` to the log,
      level info.
3. If the request has no system_profiles, continue with step 5.
4. Sort the profiles into complete, incomplete and invalid profiles.
   a. For each incomplete profile, look for a Profile with the same type
      and identifier. A profile that is found is known. It counts as
      complete, with the data of the Profile row.
   b. If there is an invalid profile, or an incomplete profile that is
      not known, set the response header `X-System-Profiles-Action` to
      `clear-cache`.
   c. If there is a complete or a known profile, run store-profiles for
      the System with these profiles. If the database reports that the
      System does not exist any more → invalid_credentials. On another
      failure, write a warning to the log, set the same response header,
      and continue.
5. Run refresh-system-token.
6. Answer with the status 204 and no body.

POSTCONDITIONS:
- the System has at most one SystemUptime per day
- scc_registered_at of the System is none, so rmt-cli sends the System to
  SCC completely the next time

ERRORS:
- invalid_credentials: status 401, message M01
- every error of authenticate-system

## BEHAVIOR: deregister-system
Constraint: required

`DELETE /connect/systems`. A client removes its registration.

INPUTS:
```
credentials: Credentials
```

OUTPUTS:
```
status 204, no body
```

PRECONDITIONS:
- the request was routed by route-request

STEPS:
1. Run authenticate-system; on failure → the error of
   authenticate-system.
2. Delete the System, its Activation rows, its SystemUptime rows and its
   SystemProfile rows.
3. Delete every Profile that had a SystemProfile row of this System and
   that has no SystemProfile row now.
4. If scc_system_id of the System has a value, create a
   DeregisteredSystem with that value, unless one exists.
5. Answer with the status 204 and no body.

POSTCONDITIONS:
- no System has the id of the deleted System
- no Profile exists that no System uses

ERRORS:
- every error of authenticate-system

## BEHAVIOR: list-activations
Constraint: required

`GET /connect/systems/activations`. The activations of the System, each
with its service and product.

INPUTS:
```
credentials: Credentials
```

OUTPUTS:
```
status 200, body: list of ActivationResponse
```

PRECONDITIONS:
- the request was routed by route-request

STEPS:
1. Run authenticate-system; on failure → the error of
   authenticate-system.
2. For each Activation of the System, make an ActivationResponse. Its
   service is the ServiceResponse of render-product for the Service of
   the Activation, with an empty obsoleted_service_name.
3. Answer with the status 200 and the list.

POSTCONDITIONS:
- the database has no change other than those of authenticate-system

ERRORS:
- every error of authenticate-system

## BEHAVIOR: show-product
Constraint: required

`GET /connect/systems/products`. The description of one product that the
System has activated.

INPUTS:
```
credentials: Credentials
identifier:  string
version:     string
arch:        string
```

OUTPUTS:
```
status 200, body: ProductResponse
```

PRECONDITIONS:
- the request was routed by route-request

STEPS:
1. Run authenticate-system; on failure → the error of
   authenticate-system.
2. Run find-product; on failure → the error of find-product.
3. Run check-product-ready; on failure → the error of
   check-product-ready.
4. Run check-base-products; on failure → the error of
   check-base-products.
5. The System can read the Product in two cases. In every other case →
   product_not_activated.
   a. The Product is one of the products of the System.
   b. The identifier of the Product is `sles`, and the System has a
      product whose identifier contains `micro`. Both comparisons ignore
      the case of letters. The System also has a product with the arch
      of the Product.
6. Answer with the status 200 and the ProductResponse of render-product
   for the Product, with the Product as the root product.

POSTCONDITIONS:
- the database has no change other than those of authenticate-system

ERRORS:
- product_not_activated: status 422, message M08 with the friendly name
- every error of authenticate-system, find-product, check-product-ready
  and check-base-products

## BEHAVIOR: activate-product
Constraint: required

`POST /connect/systems/products`. The System activates a product. The
answer has the service of the product, with the address that zypper
reads the repositories from.

INPUTS:
```
credentials: Credentials
identifier:  string
version:     string
arch:        string
token:       string or none    // a registration code
```

OUTPUTS:
```
status 201, body: ServiceResponse
header System-Token             // as refresh-system-token says
```

PRECONDITIONS:
- the request was routed by route-request

STEPS:
1. Run authenticate-system; on failure → the error of
   authenticate-system.
2. Run find-product; on failure → the error of find-product.
3. Run check-product-ready; on failure → the error of
   check-product-ready.
4. Run load-subscription; on failure → the error of load-subscription.
5. Run check-base-products; on failure → the error of
   check-base-products.
6. Find the Activation of the System for the Service of the Product. If
   there is none, create it. If the database reports that the System
   does not exist any more → system_gone.
7. If load-subscription gave a Subscription and the proxy_byos_mode of
   the System is not byos, set it as the Subscription of the Activation.
8. If step 6 created the Activation, or step 7 set a Subscription, set
   scc_registered_at of the System to none.
9. Run refresh-system-token.
10. Answer with the status 201 and the ServiceResponse of render-product
    for the Service, with an empty obsoleted_service_name.

POSTCONDITIONS:
- the System has exactly one Activation for the Service of the Product
- a second request with the same parameters creates no second Activation

ERRORS:
- system_gone: status 422, body `{"errors":"The system is not valid or no longer exists"}`
- every error of authenticate-system, find-product, check-product-ready,
  load-subscription and check-base-products

## BEHAVIOR: upgrade-product
Constraint: required

`PUT /connect/systems/products`. The System replaces a product with
another version of it, as one step of a migration.

INPUTS:
```
credentials: Credentials
identifier:  string
version:     string
arch:        string
token:       string or none
```

OUTPUTS:
```
status 201, body: ServiceResponse
header System-Token             // as refresh-system-token says
```

PRECONDITIONS:
- the request was routed by route-request

STEPS:
1. Run authenticate-system; on failure → the error of
   authenticate-system.
2. Run find-product; on failure → the error of find-product.
3. Run load-subscription; on failure → the error of load-subscription.
4. Run check-base-products; on failure → the error of
   check-base-products.
5. The related products are the Product, its predecessors and its
   successors. If the System has an Activation for the Service of a
   related product, the service name of the first such Service is the
   obsoleted service name. Without one it is the empty text.
6. In one transaction: delete the activations of the System for the
   related products. Then create the Activation for the Service of the
   Product, as steps 6 and 7 of activate-product say; if the System does
   not exist any more → system_gone.
7. Set scc_registered_at of the System to none.
8. Run refresh-system-token.
9. Answer with the status 201 and the ServiceResponse of render-product
   for the Service, with the obsoleted service name.

POSTCONDITIONS:
- the System has an Activation for the Product and none for its
  predecessors and successors
- the server does not check that the repositories of the Product are
  mirrored

ERRORS:
- system_gone: status 422, body `{"errors":"The system is not valid or no longer exists"}`
- every error of authenticate-system, find-product, load-subscription
  and check-base-products

## BEHAVIOR: deactivate-product
Constraint: required

`DELETE /connect/systems/products`, API version 4 only. The System
removes the activation of an extension or of a module.

INPUTS:
```
credentials: Credentials
identifier:  string
version:     string
arch:        string
```

OUTPUTS:
```
status 200, body: ServiceResponse
header System-Token             // as refresh-system-token says
```

PRECONDITIONS:
- the request was routed by route-request with the API version v4

STEPS:
1. Run authenticate-system; on failure → the error of
   authenticate-system.
2. Run find-product; on failure → the error of find-product.
3. If the product_type of the Product is base → base_product.
4. If the System has an Activation for a product that is an extension of
   the Product, under any root product → has_dependents.
5. Find the Activation of the System for the Service of the Product; if
   there is none → not_activated.
6. Delete the Activation. Set scc_registered_at of the System to none.
   Write `Product '<friendly name>' deactivated` to the log, level info.
7. Run refresh-system-token.
8. Answer with the status 200 and the ServiceResponse of render-product
   for the Service, with an empty obsoleted_service_name.

POSTCONDITIONS:
- the System has no Activation for the Product

ERRORS:
- base_product: status 422, message M12 with the name of the Product
- has_dependents: status 422, message M13 with the name of the Product
- not_activated: status 422, message M14 with the name of the Product
- every error of authenticate-system and find-product

## BEHAVIOR: synchronize-products
Constraint: required

`POST /connect/systems/products/synchronize`, API version 4 only. The
client sends the products that are installed. The server removes the
activations of all other products of the System.

INPUTS:
```
credentials: Credentials
products:    list of ProductQuery
```

OUTPUTS:
```
status 200, body: list of ProductResponse
header System-Token             // as refresh-system-token says
```

PRECONDITIONS:
- the request was routed by route-request with the API version v4

STEPS:
1. Run authenticate-system; on failure → the error of
   authenticate-system.
2. If the request has no parameter `products`, or an empty one →
   missing_products.
3. For each entry of products, look among the products of the System.
   Find the Product with the identifier, the arch and one of the version
   variants of the version. An entry without such a Product is ignored.
4. In one transaction: for each product of the System that step 3 did
   not find, delete its Activation and write
   `Product '<friendly name>' de-activated on system <id>` to the log,
   level info.
5. If step 4 deleted an Activation, set scc_registered_at of the System
   to none.
6. Run refresh-system-token.
7. Answer with the status 200 and the ProductResponse of each product
   that the System has now. Each Product is its own root product. The
   base address for these answers has no port.

POSTCONDITIONS:
- every product of the System was named in the request
- the request activates no product

ERRORS:
- missing_products: status 400
- every error of authenticate-system

## BEHAVIOR: online-migrations
Constraint: required

`POST /connect/systems/products/migrations`. The possible online
migrations for the installed products of a running system.

INPUTS:
```
credentials:        Credentials
installed_products: list of ProductQuery
```

OUTPUTS:
```
status 200, body: list of list of UpgradePathItem
```

PRECONDITIONS:
- the request was routed by route-request

STEPS:
1. Run authenticate-system; on failure → the error of
   authenticate-system.
2. If the request has no parameter `installed_products` →
   missing_parameters, with that name.
3. For each entry of installed_products, find the Product with the
   identifier, the arch and one of the version variants. When the entry
   has a release_type, the Product has it too. An entry without such a
   Product is ignored.
4. Run migration-paths with the kind online and these products; on
   failure → the error of migration-paths.
5. Answer with the status 200 and one list per migration, with one
   UpgradePathItem per product, in the order of migration-paths. An
   empty migration is left out.

POSTCONDITIONS:
- the database has no change other than those of authenticate-system

ERRORS:
- missing_parameters: status 422, message M02
- every error of authenticate-system and migration-paths

## BEHAVIOR: offline-migrations
Constraint: required

`POST /connect/systems/products/offline_migrations`. The possible
migrations to one target base product, for an upgrade with an
installation medium.

INPUTS:
```
credentials:         Credentials
installed_products:  list of ProductQuery
target_base_product: ProductQuery
```

OUTPUTS:
```
status 200, body: list of list of UpgradePathItem
```

PRECONDITIONS:
- the request was routed by route-request

STEPS:
1. Run authenticate-system; on failure → the error of
   authenticate-system.
2. If the request does not have both parameters `installed_products`
   and `target_base_product` → missing_parameters, with the names that
   are missing.
3. Find the installed products as step 3 of online-migrations says, and
   the target Product in the same way.
4. Run migration-paths with the kind offline, the installed products and
   the target Product; on failure → the error of migration-paths.
5. Answer as step 5 of online-migrations says. A target that step 3 did
   not find gives an empty list.

POSTCONDITIONS:
- the first product of every migration is the target Product

ERRORS:
- missing_parameters: status 422, message M02
- every error of authenticate-system and migration-paths

## BEHAVIOR: list-subscription-products
Constraint: required

`GET /connect/subscriptions/products`, API version 4 only. The products
that a registration code covers. An installer shows them before the
system is registered.

INPUTS:
```
registration code: string        // from the Authorization header
identifier:        string or none
version:           string or none
arch:              string or none
release_type:      string or none
```

OUTPUTS:
```
status 200, body: list of ProductResponse
```

PRECONDITIONS:
- the request was routed by route-request with the API version v4

STEPS:
1. Run authenticate-subscription; on failure → the error of
   authenticate-subscription.
2. Take the products of the Subscription. For each parameter that the
   request has, keep the products with that value. For version, keep the
   products with one of the version variants.
3. Answer with the status 200 and the ProductResponse of each product.
   Each Product is its own root product.

POSTCONDITIONS:
- the database has no change

ERRORS:
- every error of authenticate-subscription

## BEHAVIOR: list-installer-repositories
Constraint: required

`GET /connect/repositories/installer`, API version 4 only. The
repositories with updates for the installer of a product. The request
needs no authentication.

INPUTS:
```
identifier:   string
version:      string
arch:         string
release_type: string or none
```

OUTPUTS:
```
status 200, body: list of RepositoryResponse
```

PRECONDITIONS:
- the request was routed by route-request with the API version v4

STEPS:
1. If the request does not have the parameters `identifier`, `version`
   and `arch` → missing_parameters, with the names that are missing.
2. Find the Product with the identifier, the arch, one of the version
   variants, and the release_type. Without the parameter release_type,
   or with an empty one, the Product must have no release_type. If there
   is no such Product → product_not_found.
3. Answer with the status 200 and the RepositoryResponse of each
   repository of the Product that has installer_updates true and
   mirroring_enabled true.

POSTCONDITIONS:
- the database has no change

ERRORS:
- missing_parameters: status 422, message M02
- product_not_found: status 422, message M21 with the identifier, the
  version variants and the arch, separated by one space

## BEHAVIOR: service-index
Constraint: required

`GET /services/<id>` and `GET /services/<id>/repo/repoindex.xml`. The
repository index of one service, in the XML form that zypper reads for a
service of the type "repository index service".

INPUTS:
```
id:          integer            // Service.id, from the path
credentials: Credentials or none
```

OUTPUTS:
```
status 200, content type application/xml, body: the repository index
```

PRECONDITIONS:
- none

STEPS:
1. If the header `User-Agent` starts with `zypp`, in any case of
   letters, run authenticate-system in the mode that accepts
   duplicates; on failure → the error of authenticate-system. Requests
   of other clients need no authentication.
2. Find the Service with the id; if there is none → service_not_found.
3. Take the repositories of the Service that have installer_updates
   false.
4. Write one element `repoindex` with the attribute `ttl="86400"`. For
   each repository it has one empty element `repo` with these
   attributes, in this order: `url`, `alias`, `name`, `autorefresh`,
   `enabled`. alias and name are the name of the Repository. autorefresh
   and enabled are `true` or `false`. url is the external_url for a
   redirected repository (see render-product), and the mirror URL of
   render-product for every other repository.
5. Answer with the status 200 and this XML text. The text has no XML
   declaration.

POSTCONDITIONS:
- the index has a repository whether or not it is mirrored
- the database has no change other than those of authenticate-system

ERRORS:
- service_not_found: status 404, content type application/xml, body
  `<?xml version="1.0" encoding="UTF-8"?>`, a line break, and
  `<hash><error>Requested service not found</error><localized-error>Requested service not found</localized-error></hash>`
  with each element on its own line
- every error of authenticate-system

## BEHAVIOR: legacy-service-index
Constraint: required

`GET /repo/repoindex.xml`. The repository index of all products of one
system. Clients that were registered with the predecessor of RMT, the
Subscription Management Tool (SMT), use this address.

INPUTS:
```
credentials: Credentials
```

OUTPUTS:
```
status 200, content type application/xml, body: the repository index
```

PRECONDITIONS:
- none

STEPS:
1. Run authenticate-system; on failure → the error of
   authenticate-system.
2. Take the repositories of the services of the activations of the
   System that have mirroring_enabled true.
3. Make the credentials name: the text `SMT-`, then the base address of
   the request with the scheme `http`. In that text replace `://` by
   `_`, then every `.` by `_`. Example: `SMT-http_rmt_example_com`.
4. Write one element `repoindex` without attributes, with one element
   `repo` per repository, as step 4 of service-index says. The url of a
   repository that is not redirected is its mirror URL with the query
   `credentials=<credentials name>`.
5. Answer with the status 200 and this XML text.

POSTCONDITIONS:
- the database has no change other than those of authenticate-system

ERRORS:
- every error of authenticate-system

## BEHAVIOR: health-status
Constraint: required

`GET /api/health/status`. A load balancer or a monitor asks whether the
server answers.

INPUTS:
```
none
```

OUTPUTS:
```
status 200, body: {"state":"online"}
```

PRECONDITIONS:
- none

STEPS:
1. Answer with the status 200 and the JSON object `{"state":"online"}`.

POSTCONDITIONS:
- the server did not use the database for this answer

ERRORS:
- none

## BEHAVIOR: static-files
Constraint: required

`GET` and `HEAD` for a file below the PublicDirectory. With the reverse
proxy in front, the proxy answers these requests itself. Without it, the
server answers them.

INPUTS:
```
path: string                    // the path of the request
```

OUTPUTS:
```
status 200, body: the content of the file
```

PRECONDITIONS:
- no route of route-request matches the path

STEPS:
1. Decode the path. If it has a `..` part → not_found.
2. ReadFile(path) below the PublicDirectory. For a directory, read the
   file `index.html` in it. On NotFound → not_found.
3. Answer with the status 200 and the content. The content type follows
   from the extension of the file name. For HEAD the answer has no body.

POSTCONDITIONS:
- the server reads no file outside the PublicDirectory
- the server lists no directory

ERRORS:
- not_found: status 404

## BEHAVIOR: export-metrics
Constraint: supported

Metrics of the server in the Prometheus text format. The server has them
only when Configuration.scc.metrics.enabled is true.

TODO for a later Version: the maintainer moved this behavior to a later
Version. A translation leaves it out until this note is removed. Until
then the server reads Configuration.scc.metrics and does nothing with
it. It keeps no metrics and has no metrics address, also when
metrics.enabled is true.

INPUTS:
```
none
```

OUTPUTS:
```
status 200, body: the metrics in the Prometheus text format
```

PRECONDITIONS:
- Configuration.scc.metrics.enabled is true

STEPS:
1. For every request that route-request passes to a behavior, add 1 to
   the counter `rails_started_requests_total`. Its labels are
   `controller`, `action`, `format` and `method` of the request.
2. Give every metric the labels `environment` with the value
   `production` and `application` with the value `rmt`.
3. On `GET /metrics` at the metrics address, answer with the status 200
   and all metrics; if metrics are not enabled → not_found.

POSTCONDITIONS:
- with metrics.enabled false the server keeps no metrics and has no
  metrics address

ERRORS:
- not_found: status 404

Not decided [?]: the metrics address, the metrics other than
`rails_started_requests_total`, and the use of metrics.job_name. RMT
3.2.0 takes them from the defaults of its metrics library. The
maintainer decides these points when the behavior comes back.

## BEHAVIOR: serve
Constraint: required

The server process. It is the default command of the binary.

INPUTS:
```
arguments: ServerArguments
the environment variables PORT, LOG_TO_JOURNALD and RMT_TEST_ROOT
```

OUTPUTS:
```
exit code: 0 after a shutdown that a signal asked for; 1 or 2 as ERRORS says
```

PRECONDITIONS:
- database-setup ran on the database of the Configuration

STEPS:
1. Read the arguments. Each has the form `name=value`. If an argument
   has another form or an unknown name, or the command word is unknown →
   bad_arguments.
2. Run load-configuration; on failure → bad_configuration.
3. If write-log uses the journal format, write `RMT version <Version>`
   to the log, level info. In the other format the server does not
   write this line.
4. The listen address is the argument `listen`. Without this argument
   it is `127.0.0.1` with the port of the environment variable `PORT`.
   When `PORT` is not set or is empty, the port is 4224. If the value
   of `PORT` is used and is not an integer from 1 to 65535 → bad_port.
5. Listen on the listen address; on failure → cannot_listen.
6. Answer requests as route-request says. The server handles up to
   web_server.workers times web_server.max_threads requests at the same
   time. It opens at most web_server.workers times database.pool
   database connections. A request that needs a connection waits for a
   free one. If no connection is free after 5 seconds, the request ends
   as an unexpected failure of route-request, with the status 500. The
   setting web_server.min_threads has no effect.
7. On the signal SIGTERM or SIGINT: accept no new connection, finish the
   requests that are in work, and end with the exit code 0.

POSTCONDITIONS:
- the server starts when the database cannot be reached. A request that
  needs the database then gets the status 500, and later requests work
  when the database is back.
- after the shutdown no request was cut off in the middle of its answer

ERRORS:
- bad_arguments: exit code 2, one line on standard error that names the
  argument
- bad_configuration: exit code 2, the message of load-configuration on
  standard error
- bad_port: exit code 2, one line on standard error that names the
  variable PORT and its value
- cannot_listen: exit code 1, one line on standard error that names the
  address

RMT 3.2.0 starts web_server.workers processes with web_server.min_threads
to web_server.max_threads threads each. Each process opens up to
database.pool database connections. This specification gives the limits
that follow from these numbers.

## BEHAVIOR: database-setup
Constraint: required

The command `rmt-server database-setup`. It creates the database and its
tables, and it updates the database of an older RMT. The unit
`rmt-server-migration.service` runs it before the server starts, on
every start.

INPUTS:
```
arguments: ServerArguments
```

OUTPUTS:
```
standard output: one line for each schema step that the command applied
exit code: 0 when the database has the tables and all 41 schema versions
```

PRECONDITIONS:
- MariaDB and PostgreSQL: the user of Configuration.database can create
  the database, or the database exists and the user can create tables
  in it
- MariaDB, for the database of an older RMT: the user can also change
  and delete columns, indexes and rows of its tables
- SQLite 3: the directory of the database file exists, and the user of
  the process can write to it

STEPS:
1. Run load-configuration; on failure → bad_configuration.
2. With MariaDB and PostgreSQL, connect to the database server; on
   failure → database_unreachable.
3. If the database does not exist, CreateDatabase(); on failure →
   database_unreachable. With SQLite 3 the database is the database
   file, and the new file gets the mode 0640.
4. Call AcquireSetupLock(); if the result is busy → setup_running; on
   failure → database_unreachable.
5. Read SchemaVersions(); on failure → database_unreachable. The table
   of schema steps below has the 41 versions of this Version. The two
   versions `20260618151105` and `20260618160300` of RMT 2.28 are
   accepted too, and they have no effect.
   a. If a version is not one of these 43 → unsupported_schema.
   b. Without a version, the database is new. If it already has a
      table that TYPES names → incomplete_schema. In every other case,
      create every table of TYPES with its unique keys. Then add one
      row for each of the 41 versions to the table `schema_migrations`.
      The command creates that table when it is not there. The tables
      are made so that the rules of INTERFACES for the engines apply.
      With PostgreSQL and SQLite 3, all of this is one transaction.
   c. With all 41 versions: change nothing.
   d. In every other case the database is one of an older RMT. If the
      engine is not MariaDB, or the version `20180420145408` is not
      there → incomplete_schema.
   e. Apply each schema step whose version is not there, in the order
      of the table. After each step, add its version to
      `schema_migrations` and print `Schema step <version> applied.`;
      if the database refuses a change of a step → schema_update_failed.
6. Call ReleaseSetupLock(), also when step 5 ended with an error.
7. End with the exit code 0.

The schema versions and the names of the tables and columns are the
same with each engine.

With MariaDB, step 5b is not one transaction. A run that ends in the
middle of it leaves tables without versions. The next run then ends
with incomplete_schema. A person must delete the new database before a
further run.

The schema steps. They are the 41 steps of RMT 3.2.0, with its version
numbers. A database of an older RMT is a MariaDB database, so the steps
are for MariaDB. After all steps the database has the tables of TYPES
and the table `hw_infos`.

| No. | Version | Change |
|---|---|---|
| 1 | 20180420145408 | Creates the first tables of RMT. Every database of RMT has this version. |
| 2 | 20181030125058 | products_extensions gets the column migration_extra (boolean), if it does not have it. Then the default of the column becomes false. |
| 3 | 20181204130210 | systems loses the columns target, guid and secret. |
| 4 | 20190102125933 | hw_infos gets the column instance_data (text). |
| 5 | 20190118125927 | products gets the column friendly_version (string). |
| 6 | 20190320120959 | systems gets a unique index on login. |
| 7 | 20190717114051 | products loses the column friendly_name. |
| 8 | 20200108120334 | hw_infos gets the column cloud_provider (string). systems gets the columns scc_registered_at (datetime) and scc_system_id (bigint). The table deregistered_systems is new, with id, scc_system_id (bigint, not null, unique index), created_at and updated_at. |
| 9 | 20200205123840 | No change. RMT 3.2.0 writes the value false into migration_extra where the value is false already. |
| 10 | 20200403075822 | Data: every Subscription with the kind `provisional` gets the kind `evaluation`. |
| 11 | 20200715151211 | downloaded_files loses its index on checksum_type and checksum, if it has one. It gets an index on these two columns that is not unique. |
| 12 | 20200723124836 | Data: where several rows of downloaded_files have the same local_path, all are deleted except the row with the highest id. Rows without a local_path stay. Then downloaded_files gets a unique index on local_path. |
| 13 | 20200916104804 | Data: where several repositories have the same scc_id, each of them gets the scc_id none. Then repositories gets a unique index on scc_id. |
| 14 | 20200916120607 | repositories gets the column friendly_id (string) with a unique index. Data, in the order of the ids: a Repository with an scc_id gets that number as friendly_id. A Repository without one gets a friendly_id that is made from its name (see below). |
| 15 | 20211006102307 | activations gets the column subscription_id (bigint), with a foreign key to subscriptions. |
| 16 | 20211017185107 | systems gets the column proxy_byos (boolean, default false). Data: every System gets the value false. |
| 17 | 20220113074644 | Data: every Product with an id below 0 is deleted (see below). |
| 18 | 20220405113737 | Data: every System gets the scc_registered_at none. |
| 19 | 20220711134852 | systems gets the column system_token (string). |
| 20 | 20220711143849 | systems loses the unique index on login. |
| 21 | 20220711150340 | systems gets a unique index on login, password and system_token. |
| 22 | 20220711152732 | systems gets an index on login and password. |
| 23 | 20230717143633 | systems gets the columns system_information (json) and instance_data (string). |
| 24 | 20230814105634 | systems.instance_data becomes a column of the kind text. Data: every System with a row in hw_infos gets a JSON object as system_information. Its members are cpus, sockets, hypervisor, arch, uuid and cloud_provider, with the values of that row. A value that is none or an empty text becomes the JSON value null. The System also gets the instance_data of that row. |
| 25 | 20240111200053 | The table system_uptimes is new, with id, system_id (bigint, not null, foreign key to systems), online_at_day (date, not null), online_at_hours (24 bytes, not null), created_at and updated_at. It has a unique index on system_id and online_at_day. |
| 26 | 20240129140413 | Data: the repositories with the scc_id 1963 and 1736 are deleted. |
| 27 | 20240620111456 | Data: every Product with the cpe `cpe:/o:suse:res-ha-ltss:7` is deleted (see below). |
| 28 | 20240711154147 | systems gets an index on system_token. |
| 29 | 20240729103525 | systems gets the column proxy_byos_mode (integer, default 0). |
| 30 | 20240821114908 | repositories.local_path and downloaded_files.local_path become columns of the kind string for 512 characters. |
| 31 | 20250121104357 | systems gets the column pubcloud_reg_code (string). |
| 32 | 20250319155325 | Data, in this order: every System with proxy_byos false and an instance_data that is not none gets the proxy_byos_mode 1. Every System with proxy_byos true gets 2. Every System without a proxy_byos_mode gets 0. |
| 33 | 20251106161700 | The table profiles is new, with id, profile_type (string, not null), identifier (string, not null), data (text, not null), last_synced_at (timestamp), created_at and updated_at. It has a unique index on profile_type and identifier. |
| 34 | 20251106164009 | The table system_profiles is new, with id, system_id (bigint, not null, index, foreign key to systems), profile_id (bigint, not null, index, foreign key to profiles), created_at and updated_at. It has a unique index on system_id and profile_id. |
| 35 | 20251113142033 | Data: three products are deleted (see below). They are the products with the id 2934 or 2935 and the name `SUSE Linux Enterprise Server for SAP Applications`, and the Product with the id 2938 and the name `SUSE Linux Enterprise High Availability Extension`. |
| 36 | 20260108092033 | systems gets an index on hostname. |
| 37 | 20260626153118 | profiles.data becomes a column of the kind long text. |
| 38 | 20260626153653 | systems loses the column proxy_byos, if it has it. |
| 39 | 20260902112523 | systems gets an index on last_seen_at, if it does not have one. |
| 40 | 20261127120000 | Data: every Profile whose data is not JSON text gets its data as one JSON string. The data `abc` becomes `"abc"`. |
| 41 | 20261215164012 | Data: every System without a last_seen_at gets its created_at as last_seen_at. |

The versions that a database of RMT has. The numbers are those of the
table of steps:

| Database of | Versions |
|---|---|
| RMT 2.25 | 1 to 32, 35 and 36 |
| RMT 2.28 | 1 to 36, and the two versions `20260618151105` and `20260618160300` |
| RMT 3.1.0 | 1 to 38 |
| RMT 3.2.0 at the tag `v3.2.0` | 1 to 39 |
| RMT 3.2.0 at the commit of the section Origin | 1 to 41 |

A database does not always have the first versions without a gap, as
the row of RMT 2.25 shows. For this reason step 5e looks at every
version, not only at the highest one.

Rules for the schema steps:

- A step names an index by its table and its columns. The names of
  indexes and of foreign keys are free.
- A column can be none, unless the step says `not null`. A column has
  no default, unless the step names one.
- A step that adds a column gives it no value in the rows that exist.
  A default applies to the rows that are created later.
- A step that changes the kind of a column keeps its values, its
  default and its `not null`.
- A new table has the column `id` as its key. The database gives a new
  row the next id. The table has the default character set and the
  default collation of the database.
- The columns created_at and updated_at of a new table are `not null`.
- A foreign key of a step deletes no dependent row. The database
  refuses to delete a row that such a key still names.
- `Data` marks a change of rows.
- The changes of one step are not one transaction. A step that failed
  can leave a part of its changes.

The kinds of columns in the table of steps:

| Kind | Column of MariaDB |
|---|---|
| string | `varchar(255)` |
| string for 512 characters | `varchar(512)` |
| text | `text` |
| long text | `longtext` |
| integer | `int` |
| bigint | `bigint` |
| boolean | `boolean` |
| datetime | `datetime` |
| timestamp | `timestamp` |
| date | `date` |
| json | `json` |
| 24 bytes | `binary(24)` |
| id | `bigint` that counts up by itself, the primary key |
| created_at and updated_at | `datetime` in step 8, and `datetime(6)` in the steps 25, 33 and 34 |

The friendly_id of step 14 for a Repository without an scc_id:

1. Take the name. Drop the white space at its ends. Replace every run
   of white space with `-`. Remove every character that is not a
   letter, a digit, `-` or `_`. Change capital letters to small
   letters.
2. If the result is empty, the Repository keeps the friendly_id none.
3. If the result has the digits 0 to 9 only, or no Repository has it as
   friendly_id, it is the friendly_id.
4. In every other case, look at the repositories whose friendly_id is
   the result, a `-` and a whole number. The friendly_id is the result,
   a `-`, and the highest of these numbers plus 1. Without such a
   Repository the number is 1.

A schema step deletes a Product in this way. The changes for one
Product are one transaction:

1. If the Product has a Service: set scc_registered_at to none in every
   System that has an Activation of the Service. Then delete the
   Service.
2. Delete the ProductPredecessor rows that have the Product as product
   or as predecessor.
3. Delete the Product.

The database deletes the dependent rows of the Service and of the
Product itself, as INTERFACES says. If the database refuses to delete
the Product, the schema step fails. This can happen when a
ProductExtension row still has the Product as root product.

POSTCONDITIONS:
- a run on a database with all 41 versions changes nothing
- the command deletes no table and no row of `schema_migrations`
- the command changes and deletes rows and columns of other tables only
  as the schema steps say
- a schema step that failed has no row in `schema_migrations`, and the
  next run applies that step again from its start
- two runs of this command never work on the tables of one database at
  the same time
- with SQLite 3, the database file belongs to the user of the process

ERRORS:
- bad_configuration: exit code 2
- database_unreachable: exit code 1, one line on standard error with the
  message of the database
- setup_running: exit code 1, with the line
  `Another process sets up this database.` on standard error
- unsupported_schema: exit code 1, with the line
  `The database has the schema version <value>, which this server does not know.`
  on standard error. `<value>` is the highest version that the server
  does not know.
- incomplete_schema: exit code 1, with the line
  `The schema versions of the database are not complete, and this server cannot update it.`
  on standard error
- schema_update_failed: exit code 1, with the line
  `The schema step <version> failed: <message of the database>` on
  standard error

## BEHAVIOR: database-copy
Constraint: required

The command `rmt-server database-copy from=FILE`. It copies the rows of
all tables from one database into another one. A person uses it to move
RMT to another engine or to another database server. No unit runs it.

The source is the database of the configuration file FILE. The target
is the database of the Configuration. That is the database of
`/etc/rmt.conf` or of the argument `config`.

INPUTS:
```
arguments: ServerArguments
the environment variable RMT_TEST_ROOT
```

OUTPUTS:
```
standard output: one line for each table, and one last line
exit code: 0 when the target has every row of the source
```

PRECONDITIONS:
- no server and no other program of RMT uses the source or the target
  while the command runs. The command does not check this.
- the database user of the source can read every table of the source
- the target meets the preconditions of database-setup

STEPS:
1. Read the arguments, as step 1 of serve says; if the argument `from`
   is absent → bad_arguments.
2. Run load-configuration. Its result names the target; on failure →
   bad_configuration.
3. Run load-configuration with the path of `from`. Its result names the
   source, and only its part `database` is used; on failure →
   bad_source_configuration.
4. If the user of the process is root, change the group of the process
   to `nginx` and its user to `_rmt`; on failure → no_privilege_drop.
5. If the source and the target are the same database →
   same_database. They are the same when they have the same adapter
   and the same settings for the connection and for the database. With
   SQLite 3 they are the same when they are the same file.
6. Open the source; if it does not exist or cannot be reached →
   database_unreachable. The command does not create the source.
7. Call AcquireLock on the source, with the name `rmt-cli` and 1
   second; if the result is busy → locked.
8. Read SchemaVersions() of the source. If step 5a of database-setup
   refuses a version, or one of the 41 versions is not there →
   source_not_current.
9. Look at the target; if its database server cannot be reached →
   database_unreachable.
   a. The database does not exist, or it has no schema version and no
      table that TYPES names: run the steps 3 to 6 of database-setup on
      the target; an error exit of these steps ends the command.
   b. The database has all 41 versions, and step 5a of database-setup
      refuses none of its versions: change nothing.
   c. In every other case → target_not_new.
10. Call AcquireLock on the target, with the name `rmt-cli` and 1
    second; if the result is busy → locked.
11. If a table of TYPES has a row in the target → target_not_empty.
12. Copy the rows. All reads of the source are one ReadSnapshot. All
    writes to the target are one InTransaction, which ends after the
    last table. For each table of the list below, in its order:
    a. Read every row of the table from the source, in the order of
       the ids.
    b. Write each row to the target, with the same value in every
       column; if the target refuses a row → row_refused. On another
       failure of a database → copy_failed.
    c. Print `Rows copied from the table <table>: <number of rows>`.
13. Call ReleaseLock for each lock that the command has, also when a
    step ended with an error.
14. Print `The copy is complete.` and end with the exit code 0.

The tables, in the order of the copy. A row comes after the rows that
it refers to:

```
products
products_extensions
product_predecessors
services
repositories
repositories_services
subscriptions
subscription_product_classes
systems
activations
profiles
system_profiles
system_uptimes
deregistered_systems
downloaded_files
```

These are all tables of TYPES. The command copies no other table. A
database that RMT 3.2.0 made also has the tables `schema_migrations`,
`hw_infos` and `ar_internal_metadata`. The command does not copy them,
and the target has its own 41 schema versions.

The same value in a column means:

- a text has the same characters
- a number and a boolean value are equal, and none stays none
- a Timestamp is the same time in whole seconds, as rule 3 of
  INTERFACES says
- system_information is the same JSON value. Its text can differ in
  white space and in the order of the members.
- the columns id, created_at and updated_at are copied as every other
  column

Every pair of engines is permitted, also two databases of the same
engine.

POSTCONDITIONS:
- the command changes no table and no row of the source
- after the exit code 0, the target has the rows of the source in
  every table of the list. They are the rows that the source had at
  the start of step 12.
- after every other end, also after a signal or a crash, the target has
  no row that this run copied
- the tables that step 9a created stay, also after an error
- a row that is created after the copy gets an id above every copied
  id, as rule 4 of INTERFACES says
- with SQLite 3 as the target, a new database file has the mode 0640
  and belongs to the user of the process

ERRORS:
- bad_arguments: exit code 2, one line on standard error that names the
  argument
- bad_configuration: exit code 2, the message of load-configuration on
  standard error
- bad_source_configuration: exit code 2, one line on standard error.
  It starts with `Source configuration: `, and the message of
  load-configuration follows.
- no_privilege_drop: exit code 1, with the line
  `Cannot change to user '_rmt' and group 'nginx'.` on standard error
- same_database: exit code 2, with the line
  `The source and the target are the same database.` on standard error
- database_unreachable: exit code 1, one line on standard error. It
  starts with `Source database: ` or with `Target database: `, and the
  message of the database follows.
- locked: exit code 1, with one of these lines on standard error:
  `Another command of RMT works on the source database. Wait for it to finish.`
  or
  `Another command of RMT works on the target database. Wait for it to finish.`
- source_not_current: exit code 1, with the line
  `The source database does not have the schema of this server. Run this first: rmt-server database-setup config=<path of from>`
  on standard error
- target_not_new: exit code 1, with the line
  `The target database is not new and does not have the schema of this server.`
  on standard error
- target_not_empty: exit code 1, with the line
  `The target database has rows in the table <table>. The copy needs an empty database.`
  on standard error. `<table>` is the first table of the list that has
  a row.
- row_refused: exit code 1, with the line
  `The target database refused a row of the table <table> with the id <id>: <message of the database>`
  on standard error
- copy_failed: exit code 1, with the line
  `The copy failed: <message of the database>` on standard error
- an error of database-setup from step 9a: its exit code and its line

## BEHAVIOR: cleanup-uptime-tracking
Constraint: required

The command `rmt-server cleanup-uptime-tracking`. It deletes old uptime
data. The unit `rmt-uptime-cleanup.timer` runs it once a week.

INPUTS:
```
arguments: ServerArguments
```

OUTPUTS:
```
exit code: 0
```

PRECONDITIONS:
- database-setup ran

STEPS:
1. Run load-configuration; on failure → bad_configuration.
2. Delete every SystemUptime whose online_at_day is more than 90 days
   before Now(); on a failure of the database → database_unreachable.
3. End with the exit code 0.

POSTCONDITIONS:
- no System and no other row was changed

ERRORS:
- bad_configuration: exit code 2
- database_unreachable: exit code 1

## BEHAVIOR: cleanup-profiles
Constraint: required

The command `rmt-server cleanup-profiles`. It deletes the profiles that
no system uses. The server deletes such a profile itself when its last
system goes. This command is for rows that were left after a failure.

INPUTS:
```
arguments: ServerArguments
```

OUTPUTS:
```
standard output: what was done
exit code: 0
```

PRECONDITIONS:
- database-setup ran

STEPS:
1. Run load-configuration; on failure → bad_configuration.
2. Count the Profile rows without a SystemProfile row; on a failure of
   the database → database_unreachable.
3. If the count is 0, print `No orphaned profile records detected.` and
   end with the exit code 0.
4. Print `Deleting <count> orphaned profile records...`, delete these
   rows, and print `Orphaned profile records deleted.`.
5. End with the exit code 0.

POSTCONDITIONS:
- every Profile has a SystemProfile row

ERRORS:
- bad_configuration: exit code 2
- database_unreachable: exit code 1

## BEHAVIOR/INTERNAL: load-configuration
Constraint: required

Reads the Configuration from the configuration file.

INPUTS:
```
path: string or none            // the argument config
the environment variable RMT_TEST_ROOT
```

OUTPUTS:
```
Configuration
```

PRECONDITIONS:
- none

STEPS:
1. The path of the file is the argument `config`. Without the argument
   it is `/etc/rmt.conf`, with the test directory in front when
   RMT_TEST_ROOT applies. Read the file; if it cannot be read →
   unreadable.
2. Parse it as YAML; if it is not YAML, or its top level is not a
   mapping → malformed.
3. Take the values of the keys that Configuration names. A key that is
   absent, or that has no value, gets its default. Other keys are
   ignored.
4. If the file has no key `database` → no_database.
5. If `database.adapter` is not `mysql2`, `postgresql` or `sqlite3` →
   unknown_adapter.
6. With `sqlite3`, if `database.database` is not an absolute path →
   bad_database_path.
7. With `mysql2` and `postgresql`, if `database.port` has a value that
   is not an integer from 1 to 65535 → bad_database_port.
8. web_server.min_threads, max_threads and workers: a value that is not
   an integer of 1 or more is replaced by the default.
9. connect_api.disable_system_tokens and scc.metrics.enabled are false
   for the YAML value false and without a value. Every other value
   counts as true.

POSTCONDITIONS:
- the file is not changed
- the server reads the file once, at its start. A change of the file
  takes effect after a restart.

ERRORS:
- unreadable: `Cannot read the configuration file <path>.`
- malformed: `The configuration file <path> is not a YAML mapping.`
- no_database: `Error loading database config. Please make sure that <path> is readable by the rmt process and has your database configured.`
- unknown_adapter: `Unknown database adapter <value>. Use mysql2, postgresql or sqlite3.`
- bad_database_path: `The database file <value> is not an absolute path.`
- bad_database_port: `The database port <value> is not a number from 1 to 65535.`

The environment variable RMT_TEST_ROOT names a test directory, when it
has a value. The variable then applies, and the server puts the test
directory in front of its two default paths: `/etc/rmt.conf` and
`/usr/share/rmt/public`. A path that the argument `config` or the
argument `public` gives is used as it is. The variable does not change
the path of a database file or of the socket file of a database server.
It is for tests only, and it changes nothing else. rmt-cli has the same
variable.

A process that starts as the user root ignores the variable, as rmt-cli
does. It writes no message about the variable.

The server uses these parts of the Configuration: `database`,
`scc.metrics`, `mirroring.redirect_repo_hosts`, `log_level.rails`,
`web_server` and `connect_api`. The other parts are for rmt-cli. The
configuration file has the database password and the SCC credentials. Its
owner is the user `_rmt`, and its mode is 0640.

## BEHAVIOR/INTERNAL: route-request
Constraint: required

Finds the behavior for a request.

INPUTS:
```
method:  string
path:    string
headers: the request headers
```

OUTPUTS:
```
the behavior, the ApiVersion, and the parameters of the request
```

PRECONDITIONS:
- none

STEPS:
1. Find the ApiVersion. It is v3 when the header `Accept` contains
   `application/vnd.scc.suse.com.v3+json`. In every other case it is v4.
2. Find the row of the table below for the method and the path. A row
   with `v4` in the column Versions applies to v4 only.
3. Without a row, and with the method GET or HEAD, run static-files.
   With another method → no_route.
4. Collect the parameters: those of the query string, and those of the
   body. The body is a JSON object with the content type
   `application/json`, or form data. For a name that both have, the body
   counts. If the body is not what its content type says → bad_body.
5. Run the behavior. Its answer has the content type
   `application/json; charset=utf-8`, unless the behavior says otherwise.

| Method | Path | Versions | Behavior |
|---|---|---|---|
| POST | /connect/subscriptions/systems | v3, v4 | announce-system |
| GET | /connect/subscriptions/products | v4 | list-subscription-products |
| PUT | /connect/systems | v3, v4 | update-system |
| DELETE | /connect/systems | v3, v4 | deregister-system |
| GET | /connect/systems/activations | v3, v4 | list-activations |
| GET | /connect/systems/products | v3, v4 | show-product |
| POST | /connect/systems/products | v3, v4 | activate-product |
| PUT | /connect/systems/products | v3, v4 | upgrade-product |
| DELETE | /connect/systems/products | v4 | deactivate-product |
| POST | /connect/systems/products/migrations | v3, v4 | online-migrations |
| POST | /connect/systems/products/offline_migrations | v3, v4 | offline-migrations |
| POST | /connect/systems/products/synchronize | v4 | synchronize-products |
| GET | /connect/repositories/installer | v4 | list-installer-repositories |
| GET | /services/<id> | all | service-index |
| GET | /services/<id>/repo/repoindex.xml | all | service-index |
| GET | /repo/repoindex.xml | all | legacy-service-index |
| GET | /api/health/status | all | health-status |

POSTCONDITIONS:
- a request for a v4 route with the ApiVersion v3 reaches no behavior

ERRORS:
- no_route: status 404
- bad_body: status 400, body `{"status":400,"error":"Bad Request"}`

## BEHAVIOR/INTERNAL: authenticate-system
Constraint: required

Finds the System of a request from its HTTP Basic credentials and its
system token. A clone of a registered machine has the credentials of the
original. The system token tells them apart: the client stores the token
that the server sent last, and it sends it back with the next request.

INPUTS:
```
Authorization: the header, with HTTP Basic credentials
System-Token:  the header, or absent
User-Agent:    the header, or absent
mode:          normal | accepts duplicates
```

OUTPUTS:
```
the System of the request
header System-Token             // only as step 7 says
```

PRECONDITIONS:
- none

STEPS:
1. Read the login and the password from the header `Authorization`; if
   the header is absent or has no Basic credentials → no_credentials.
2. Find the systems with this login and this password, in the order of
   their ids. The login is compared as rule 1 of the Database says,
   without the case of the letters A to Z. The password is compared
   exactly. If there is none, write
   `Could not find system with login "<login>"` to the log, level info
   → invalid_credentials.
3. In the mode that accepts duplicates, with more than one System: the
   request is authenticated, and it has no System. The behavior ends
   here without a change.
4. Choose the System:
   a. The request has no header `System-Token`: the first System. Write
      `System with login "<login>" authenticated without token header`
      to the log, level info.
   b. The request has the header, and a System has the value of the
      header as its system_token: that System. This comparison is
      exact. An empty header value
      matches a System without a system_token. Write
      `System with login "<login>" authenticated with token`
      to the log, level info. The line does not have the value.
   c. In every other case, create a copy of the first System. The copy
      has all values of the first System, a new id, created_at Now(),
      and the value of the header as its system_token. It has a copy of
      every Activation of the first System. If the Write of the copy
      gives UniqueViolation → token_conflict. The unique key ignores
      the case of letters. So this happens when the value of the header
      and the system_token of one of these systems differ only in the
      case of letters. After the Write, write
      `System with login "<login>" (ID <new id>) authenticated and duplicated from ID <first id> due to token mismatch`
      to the log, level info. The copy is the System.
5. If the header `User-Agent` starts with `zypp`, in any case of
   letters, continue with step 6. For every other client:
   a. Set the member `user_agent` of the JSON object in
      system_information to the value of the header.
   b. Set scc_registered_at to none and save the System.
6. System tokens are in use when connect_api.disable_system_tokens is
   false.
7. If system tokens are in use and the request has the header
   `System-Token`:
   a. Set last_seen_at to Now() and scc_registered_at to none. Save the
      System.
   b. Set the response header `System-Token` to the system_token of the
      System.
8. In every other case: if last_seen_at is none or more than 3 minutes
   before Now(), set last_seen_at to Now(). This step does not change
   scc_registered_at.

POSTCONDITIONS:
- last_seen_at of the System is at most 3 minutes before Now()
- a request of zypper does not change system_information

ERRORS:
- no_credentials: status 401, header
  `WWW-Authenticate: Basic realm="RMT API"`, content type text/plain,
  body `HTTP Basic: Access denied.` and a line break
- invalid_credentials: status 401, message M01
- token_conflict: status 422, body
  `{"status":422,"error":"Unprocessable Content"}`. RMT 3.2.0 gives the
  same answer.

## BEHAVIOR/INTERNAL: authenticate-subscription
Constraint: required

Finds the Subscription of a request from a registration code.

INPUTS:
```
Authorization: the header, in the form `Token token=<registration code>`
```

OUTPUTS:
```
the Subscription
```

PRECONDITIONS:
- none

STEPS:
1. Read the registration code from the header `Authorization`. The code
   can stand in double quotes. If the header is absent or has another
   form → no_token.
2. Find the Subscription with this regcode; if there is none, write
   `Token authentication with invalid regcode` to the log, level info
   → unknown_code.
3. If the status of the Subscription is not ACTIVE, write
   `Token authentication with not activated regcode` to the log, level
   info → not_active.
4. Write `Authenticated with token` to the log, level info.

No line of these steps has the registration code. RMT 3.2.0 adds the
code to each of the three lines.

POSTCONDITIONS:
- the database has no change
- a Subscription with the status ACTIVE is accepted also when its
  expires_at is in the past

ERRORS:
- no_token: status 401, header
  `WWW-Authenticate: Token realm="Application"`, content type
  text/plain, body `HTTP Token: Access denied.` and a line break
- unknown_code: status 401, message M19
- not_active: status 401, message M20

## BEHAVIOR/INTERNAL: refresh-system-token
Constraint: required

Gives the System a new system token after a request that changed it.

INPUTS:
```
the System of the request, the request headers
```

OUTPUTS:
```
header System-Token: the new token
```

PRECONDITIONS:
- the behavior that runs it had no error

STEPS:
1. If system tokens are not in use, or the request has no header
   `System-Token`: do nothing.
2. Set system_token of the System to NewUuid() and scc_registered_at to
   none. Save the System.
3. Set the response header `System-Token` to the new token.

POSTCONDITIONS:
- a client that sends its stored token gets a new one with the answer of
  update-system, activate-product, upgrade-product, deactivate-product
  and synchronize-products
- a request that ends with an error does not change the token

ERRORS:
- none

## BEHAVIOR/INTERNAL: error-response
Constraint: required

The form of an error answer, and the texts of the messages.

INPUTS:
```
an error of a behavior
```

OUTPUTS:
```
the status of the error, body: ErrorBody
```

PRECONDITIONS:
- none

STEPS:
1. For an error with a message of the table below: answer with the
   status of the error and an ErrorBody. `error` and `localized_error`
   both have the text of the message. The server has no translations.
2. For an error that a behavior describes with its own body: answer as
   the behavior says.
3. For every other failure, a failure of the database included: write
   the failure to the log, level error. Answer with the status 500 and
   the body `{"status":500,"error":"Internal Server Error"}`.
4. missing_products of synchronize-products has the body
   `{"status":400,"error":"Bad Request"}`.

In a message, `%s` and a name in `%{}` stand for a value that the
behavior gives.

| Id | Status | Message |
|---|---|---|
| M01 | 401 | `Invalid system credentials` |
| M02 | 422 | `Required parameters are missing or empty: %s` |
| M03 | 422 | `No product found` |
| M04 | 422 | `No repositories found for product: %s` |
| M05 | 422 | `Not all mandatory repositories are mirrored for product %s. Missing Repositories (by ids): %s. On the RMT server, the missing repositories can be enabled with: rmt-cli repos enable %s;  rmt-cli mirror` |
| M06 | 422 | `The product you are attempting to activate (%{product}) requires one of these products to be activated first: %{required_bases}` |
| M07 | 422 | `The product you are attempting to activate (%{product}) is not available on your system's base product (%{system_base}). %{product} is available on %{required_bases}.` |
| M08 | 422 | `The requested product '%s' is not activated on this system.` |
| M09 | 422 | `No subscription found with this registration code` |
| M10 | 422 | `The subscription with the provided Registration Code is expired` |
| M11 | 422 | `The subscription with the provided Registration Code does not include the requested product '%s'` |
| M12 | 422 | `The product "%s" is a base product and cannot be deactivated` |
| M13 | 422 | `Cannot deactivate the product "%s". Other activated products depend upon it.` |
| M14 | 422 | `%s is not yet activated on the system.` |
| M15 | 422 | `The requested products '%s' are not activated on the system.` |
| M16 | 422 | `Multiple base products found: '%s'.` |
| M17 | 422 | `No base product found.` |
| M18 | 422 | See below |
| M19 | 401 | `Unknown Registration Code.` |
| M20 | 401 | `Not yet activated Registration Code. Visit https://scc.suse.com to activate it.` |
| M21 | 422 | `No product found on RMT for: %s` |

M02: the names are separated by a comma and a space. M05 has two spaces
after the semicolon.

M18 has five lines. Each of the first four lines ends with a space
before its line break:

```
There are activated extensions/modules on this system that cannot be migrated. 
Deactivate them first, and then try migrating again. 
The product(s) are '%s'. 
You can deactivate them with 
%s
```

POSTCONDITIONS:
- no error answer has a password, a registration code or a part of the
  Configuration

ERRORS:
- none

## BEHAVIOR/INTERNAL: find-product
Constraint: required

Finds the Product that the parameters of a request name.

INPUTS:
```
identifier: string
version:    string
arch:       string
```

OUTPUTS:
```
the Product
```

PRECONDITIONS:
- none

STEPS:
1. If the request does not have the parameters `identifier`, `version`
   and `arch` → missing_parameters, with the names that are missing in
   this order. A parameter with an empty value is not missing.
2. Find the Product with the identifier, the arch and one of the
   version variants of the version. With several such products, take the
   one with the lowest id. If there is none → product_not_found.

POSTCONDITIONS:
- the database has no change

ERRORS:
- missing_parameters: status 422, message M02
- product_not_found: status 422, message M03

## BEHAVIOR/INTERNAL: check-product-ready
Constraint: required

Makes sure that the repositories of a Product are on this server, before
a client starts to use them.

INPUTS:
```
the Product
```

OUTPUTS:
```
none
```

PRECONDITIONS:
- none

STEPS:
1. If the Product has no Service → no_repositories.
2. Take the mandatory repositories of the Product. If one of them is not
   fully mirrored → not_mirrored. The message names the scc_id of each
   such repository, separated by a comma and a space.

POSTCONDITIONS:
- a Product without mandatory repositories passes the check

ERRORS:
- no_repositories: status 422, message M04 with the friendly name
- not_mirrored: status 422, message M05 with the friendly name and,
  twice, the list of ids

## BEHAVIOR/INTERNAL: check-base-products
Constraint: required

Makes sure that the System has the product that an extension or a module
needs.

INPUTS:
```
the Product, the System
```

OUTPUTS:
```
none
```

PRECONDITIONS:
- none

STEPS:
1. If the product_type of the Product is base, the check passes.
2. If the product_type of the Product is extension, and one of its
   bases has the product_type extension, the check passes.
3. If none of the bases of the Product is a product of the System →
   base_missing. `required_bases` has the friendly names of the bases,
   separated by a comma and a space.
4. If none of the root products of the Product is a product of the
   System → wrong_root. `system_base` is the friendly name of the
   product of the System with the product_type base. `required_bases`
   has the friendly names of the root products.

POSTCONDITIONS:
- the database has no change

ERRORS:
- base_missing: status 422, message M06
- wrong_root: status 422, message M07

## BEHAVIOR/INTERNAL: load-subscription
Constraint: required

Finds the Subscription for an activation.

INPUTS:
```
the Product, the System
token: string or none           // a registration code
```

OUTPUTS:
```
a Subscription or none
```

PRECONDITIONS:
- none

STEPS:
1. If the request has a token that is not empty, and the proxy_byos_mode
   of the System is not_applicable:
   a. Find the Subscription with this regcode; if there is none →
      unknown_code.
   b. If the Subscription is expired → expired.
   c. If `free` of the Product is not true, and the Product is not one
      of the products of the Subscription → not_covered.
   d. The result is this Subscription.
2. In every other case: take the activations of the System for the
   Product, its predecessors and its successors. The result is the
   Subscription of the first of them. Without such an Activation, or
   without a Subscription in it, the result is none.

POSTCONDITIONS:
- the database has no change
- an activation without a token needs no Subscription: every client of
  this server can activate every product that is mirrored

ERRORS:
- unknown_code: status 422, message M09
- expired: status 422, message M10
- not_covered: status 422, message M11 with the friendly name

## BEHAVIOR/INTERNAL: store-profiles
Constraint: required

Gives a System a set of profiles.

INPUTS:
```
the System
profiles: map of profile type to ProfileInput    // each with identifier and data
```

OUTPUTS:
```
none
```

PRECONDITIONS:
- every profile has an identifier that is not empty and data

STEPS:
1. For each profile, find the Profile with the type and the identifier.
   A Profile that exists keeps its data. If there is none, create it
   with the data as JSON text. If the database answers with
   UniqueViolation, another request created it at the same moment: read
   it again. On another failure of the database → storage_failed.
2. Make these profiles the profiles of the System. Create the
   SystemProfile rows that are missing. Delete the SystemProfile rows of
   the System for other profiles.
3. Set scc_registered_at of the System to none and save the System.
4. For each Profile that lost its row in step 2 and has no SystemProfile
   row now: delete it. A Profile that another request deleted already is
   not an error.

POSTCONDITIONS:
- the System has exactly the profiles of the input
- two requests with the same new profile create one Profile

ERRORS:
- storage_failed: the caller decides what the client gets

## BEHAVIOR/INTERNAL: migration-paths
Constraint: required

Computes the migrations that a system can do. A migration is a list of
products. Its first product is a base product, and the others are
extensions and modules, in the order in which a client activates them.

INPUTS:
```
kind:      PathKind
installed: list of Product
target:    Product or none      // for the kind offline
the System
```

OUTPUTS:
```
list of migrations, the newest first
```

PRECONDITIONS:
- none

STEPS:
1. If an installed product is not a product of the System →
   not_activated, with the friendly names of these products.
2. The base is the installed product with the product_type base. With
   more than one → several_bases, with their friendly names. With none
   → no_base.
3. The paths: for the kind online, the ProductPredecessor rows of the
   kind online. For the kind offline, all ProductPredecessor rows.
4. The candidate bases are the successors of the base along the paths.
   For the kind online, the base itself is a candidate too.
5. The installed extensions are the installed products without the
   base. For a candidate base B and an installed extension E, the
   options are the successors of E along the paths and E itself. Only
   the options that have B as a root product count.
6. For each candidate base B, make every combination of one option per
   installed extension. Each combination is one migration: B, then the
   options in the order of the installed extensions. If an installed
   extension has no option for B, B has no migration.
7. Remove the migration that is equal to the installed products.
8. If the base has a successor along the paths, and no migration is
   left → blocked. The message names the installed extensions that have
   no successor at all, and one command per such extension:
   `SUSEConnect -d -p <identifier>/<version>/<arch>`.
9. Take each migration whose base has `15` as the part of its version
   before the first `.`. Look for a Product with the identifier
   `sle-module-python2` and the arch and the version of that base. If it
   exists, add it to the migration.
10. For the kind offline: keep the migrations whose base is the target.
    If a ProductPredecessor row of the kind online leads from the
    installed base to the target, continue with step 11. In every other
    case, add more products to each migration: the extensions under its
    base that have migration_extra true or recommended true.
11. In each migration, remove repeated products and put the products
    into this order: the base first. Then, level by level, the
    extensions of each product under the base as root product, sorted by
    name. Only products of the migration count. A product of the
    migration that is not found in this way is left out.
12. Sort the migrations by the versions of their products, as a list of
    texts, in descending order. Remove repeated migrations.

POSTCONDITIONS:
- the database has no change
- no migration is equal to the installed products
- the server does not check a Subscription here

ERRORS:
- not_activated: status 422, message M15
- several_bases: status 422, message M16
- no_base: status 422, message M17
- blocked: status 422, message M18. The names are separated by a comma
  and a space, and the commands by a line break and a space.

## BEHAVIOR/INTERNAL: render-product
Constraint: required

How the server writes a Product, a Repository and a Service into an
answer.

INPUTS:
```
a Product with its root product, or a Service
the base address of the request
```

OUTPUTS:
```
ProductResponse, RepositoryResponse or ServiceResponse
```

PRECONDITIONS:
- none

STEPS:
1. The mirror URL of a Repository is the base address, the path `/repo`
   and the local_path. Example: `https://rmt.example.com/repo/test/server/15.6/x86_64/update/`.
2. A RepositoryResponse has the id, the name, the description, enabled
   and autorefresh of the Repository, and its mirror URL as url.
3. A ProductResponse has the values of the Product, with these rules:
   a. arch is none when the arch of the Product is `unknown`.
   b. friendly_name is the friendly name.
   c. free is true.
   d. eula_url is the empty text when the Product has none. In every
      other case it is the eula_url of the Product with two changes. Its
      scheme, host and port are those of the base address. Its path has
      `/repo` in front.
   e. repositories has a RepositoryResponse for every repository of the
      Product.
   f. product_type is the product_type as text.
   g. extensions has a ProductResponse for every extension of the
      Product under the root product, each with the same root product.
   h. recommended is true when a ProductExtension row with this
      extension and the root product has recommended true.
   i. available says whether the Product is available.
4. A ServiceResponse has the id of the Service and its service name. url
   is the base address, the path `/services/<id>` and the query
   `credentials=<service name>`. product is the ProductResponse of the
   Product of the Service, with that Product as the root product.
5. A Repository is redirected when its host is in the list
   mirroring.redirect_repo_hosts of the Configuration. The host of its
   external_url is equal to an entry of the list, or it ends with `.`
   and an entry. The comparison ignores the case of letters.
   service-index sends clients of a redirected repository to its
   external_url.

POSTCONDITIONS:
- every URL of an answer has the base address of its request, except
  the url of a redirected repository in a repository index

ERRORS:
- none

## BEHAVIOR/INTERNAL: write-log
Constraint: required

The log of the server.

INPUTS:
```
level:   debug | info | warn | error | fatal
message: string
the environment variable LOG_TO_JOURNALD
```

OUTPUTS:
```
one line on standard output
```

PRECONDITIONS:
- none

STEPS:
1. The log level is Configuration.log_level.rails in any case of
   letters: debug, info, warn, error, fatal or any. Another value, or no
   value, is debug.
2. Leave out a message with a level below the log level.
3. When the environment variable `LOG_TO_JOURNALD` has a value that is
   not empty, the journal format is used. Write `<N>LEVEL: message` and
   a line break to standard output. LEVEL is the level in capital
   letters. N is 7 for debug, 6 for info, 4 for warn, 3 for error and 2
   for fatal.
4. In every other case, write
   `L, [YYYY-MM-DDTHH:MM:SS.ffffff #PID] LEVEL -- : message` and a line
   break to standard output. L is the first letter of LEVEL. The time
   is the local time with six digits for the fraction of the second.
   PID is the number of the process. LEVEL is as wide as five
   characters, with spaces in front of a shorter one.

Example of step 4: `I, [2026-12-25T10:00:00.123456 #4711]  INFO -- : Authenticated with token`

The two formats are those of RMT 3.2.0 and of rmt-cli. The units of
DEPLOYMENT set `LOG_TO_JOURNALD=1`.

POSTCONDITIONS:
- the server writes no log file. The service manager collects standard
  output.
- no line has a password, a registration code or a system token

ERRORS:
- none

## PRECONDITIONS

- The database exists and has the tables of this Version. database-setup
  makes it so.
- rmt-cli filled the tables products, products_extensions,
  product_predecessors, services, repositories, repositories_services,
  subscriptions and subscription_product_classes from the data of SCC.
  Before the first run of `rmt-cli sync` the server knows no product, and
  every request that names a product gets the message M03.
- rmt-cli mirrored the repositories that clients use. The server gives a
  client the service of a product only when the mandatory repositories
  of the product are fully mirrored.
- The clients reach the server through the reverse proxy, with TLS. The
  credentials of a system and the registration codes are sent with every
  request.
- With MariaDB and PostgreSQL, the clocks of the server and of the
  database server show the same time.
- rmt-cli uses the same engine and the same database as the server.

## POSTCONDITIONS

- After a request that ends with an error of error-response, the
  database has no change of that request. The exceptions are the changes
  of authenticate-system, which stay.
- After announce-system, the client has credentials that the server
  accepts until deregister-system, or until an administrator removes the
  System with rmt-cli.
- While it answers requests, the server changes the tables systems,
  activations, profiles, system_profiles, system_uptimes and
  deregistered_systems. It only reads all other tables. The commands
  database-setup and database-copy change what their behaviors say.
- The server changes no file. The exceptions are with SQLite 3: the
  database file, the files that the engine keeps beside it, and the two
  lock files of INTERFACES.

## INVARIANTS

- [observable] the login of every System that the server creates starts with `SCC_`, and no two such systems have the same login (binds: announce-system)
- [observable] login, password and system_token together identify at most one System
- [observable] a System has at most one Activation per Service
- [observable] every save of a System by the server sets scc_registered_at to none; the one exception is step 8 of authenticate-system, which changes last_seen_at only
- [observable] every Activation that the server creates or deletes sets scc_registered_at of its System to none
- [observable] a client gets a ServiceResponse from activate-product only for a Product whose mandatory repositories are fully mirrored (binds: activate-product, check-product-ready)
- [observable] a module or an extension is activated only when the System has one of its bases and one of its root products; an extension whose base is an extension is the one exception (binds: check-base-products)
- [observable] deactivate-product never removes a base product, and never a product that an activated extension needs (binds: deactivate-product)
- [observable] `free` is true in every ProductResponse, so no client asks for a registration code for an extension (binds: render-product)
- [observable] a Profile exists only while a SystemProfile row refers to it; cleanup-profiles removes what a failure left (binds: store-profiles, deregister-system, cleanup-profiles)
- [observable] a System whose scc_system_id has a value leaves a DeregisteredSystem with that value when it is deleted (binds: deregister-system)
- [observable] a request with an Accept header for v3 reaches only the routes that the table of route-request gives for v3 (binds: route-request)
- [observable] the answer to a request for `/connect` is JSON, also for an error; the two authentication challenges of the status 401 without credentials are the exception, with plain text
- [observable] the repository index is XML, also for the error service_not_found (binds: service-index, legacy-service-index)
- [observable] a migration never has a product twice, and its first product has the product_type base (binds: migration-paths)
- [observable] the server sends no request to another host
- [observable] no log line has a password, a registration code or a system token (binds: write-log)
- [observable] no answer has a password or a registration code; the SystemResponse of the System of the request is the one exception, with its own password (binds: error-response)
- [observable] three environment variables change the behavior of the server: PORT, LOG_TO_JOURNALD and, for tests, RMT_TEST_ROOT; RMT_TEST_ROOT changes nothing for a process that starts as the user root; the other settings come from the arguments and from the configuration file (binds: serve, write-log, load-configuration)
- [observable] health-status answers without the database (binds: health-status)
- [observable] database-copy changes no table and no row of the source database (binds: database-copy)
- [observable] database-copy writes each row to the target as the source has it; the invariants above about a System or an Activation that the server creates or saves do not apply to the copy (binds: database-copy)
- [observable] after database-copy ends, the target has every row of the source or no copied row (binds: database-copy)
- [implementation] system_information is always the text of a JSON object
- [implementation] the database has an index for each lookup of this specification: systems by login and password, by system_token, by hostname and by last_seen_at; activations by system; products_extensions by product, by extension and by root product
- [implementation] the server keeps no data of a request after its answer, other than what it wrote to the database and to the metrics

## EXAMPLES

Every example applies to each of the three engines. "The database is
not available" means that the database server is stopped. With SQLite 3
it means that the database file cannot be opened.

The examples use a test database with the rows below, unless an example
says otherwise. Every example starts from these rows. The base address of
every request is `https://rmt.example.com`. The ApiVersion is v4 unless an
example gives an Accept header. System tokens are in use. "The request of
S1" is a request with the Basic credentials of the System S1 and the
header `User-Agent: SUSEConnect-ng/1.2`. A message is shown between
backticks, which are not part of it. The environment variable
`LOG_TO_JOURNALD` is `1`. `PORT` and `RMT_TEST_ROOT` are not set.

Products. Each has a Service with the id of the Product:

| Id | Identifier | Version | Arch | Type | Name | Friendly version | Class | Free |
|---|---|---|---|---|---|---|---|---|
| 100 | SLES | 15.6 | x86_64 | base | Test Server | 15 SP6 | TS | false |
| 101 | sle-module-basesystem | 15.6 | x86_64 | module | Test Basesystem Module | 15 SP6 | MODULE | true |
| 102 | sle-ha | 15.6 | x86_64 | extension | Test High Availability | 15 SP6 | HA | false |
| 103 | sle-module-legacy | 15.6 | x86_64 | module | Test Legacy Module | 15 SP6 | MODULE | true |
| 110 | SLES | 15.7 | x86_64 | base | Test Server | 15 SP7 | TS | false |
| 111 | sle-module-basesystem | 15.7 | x86_64 | module | Test Basesystem Module | 15 SP7 | MODULE | true |
| 112 | sle-ha | 15.7 | x86_64 | extension | Test High Availability | 15 SP7 | HA | false |

All products have the release_stage `released`, no release_type, and no
eula_url.

ProductExtension rows (product, extension, root): (100, 101, 100) with
recommended true, (101, 102, 100), (100, 103, 100), (110, 111, 110) with
recommended true, (111, 112, 110).

ProductPredecessor rows of the kind online: 100 before 110, 101 before
111, 102 before 112.

Repositories. Each has the external_url `https://updates.example.com`
followed by its local_path, and autorefresh true:

| Id | scc_id | Service | Name | local_path | enabled | installer_updates | mirroring_enabled | last_mirrored_at |
|---|---|---|---|---|---|---|---|---|
| 200 | 2000 | 100 | Test-Server-15.6-Updates | /test/server/15.6/x86_64/update/ | true | false | true | 2026-12-01T03:00:00Z |
| 201 | 2001 | 100 | Test-Server-15.6-Installer-Updates | /test/server/15.6/x86_64/installer/ | false | true | true | 2026-12-01T03:00:00Z |
| 202 | 2002 | 101 | Test-Basesystem-15.6-Updates | /test/basesystem/15.6/x86_64/update/ | true | false | true | 2026-12-01T03:00:00Z |
| 203 | 2003 | 102 | Test-HA-15.6-Updates | /test/ha/15.6/x86_64/update/ | true | false | false | none |
| 210 | 2010 | 110 | Test-Server-15.7-Updates | /test/server/15.7/x86_64/update/ | true | false | true | 2026-12-01T03:00:00Z |
| 211 | 2011 | 111 | Test-Basesystem-15.7-Updates | /test/basesystem/15.7/x86_64/update/ | true | false | true | 2026-12-01T03:00:00Z |
| 212 | 2012 | 112 | Test-HA-15.7-Updates | /test/ha/15.7/x86_64/update/ | true | false | true | 2026-12-01T03:00:00Z |

Product 103 has no repository.

Subscriptions:

| Id | regcode | Status | expires_at | Classes |
|---|---|---|---|---|
| 1 | CODE-TS | ACTIVE | 2099-01-01T00:00:00Z | TS |
| 2 | CODE-OLD | ACTIVE | 2020-01-01T00:00:00Z | TS |
| 3 | CODE-NEW | NOTACTIVATED | none | TS |

Systems:

| Name | Id | login | password | system_token | hostname | Activations |
|---|---|---|---|---|---|---|
| S1 | 1 | SCC_s1 | pw1 | none | host1 | Activation 1 for Service 100, Activation 2 for Service 101 |
| S2 | 2 | SCC_s2 | pw2 | none | host2 | none |

Both systems have the system_information `{"cpus":2}`, a last_seen_at of
10 minutes before the request, a scc_registered_at with a value, and no
scc_system_id.

### EXAMPLE: announce_creates_system (of: announce-system)
GIVEN:
  the test database
WHEN:
  a client sends `POST /connect/subscriptions/systems` with the body
  `{"hostname":"host3","hwinfo":{"cpus":4,"arch":"x86_64"}}`
THEN:
  the status is 201
  the body has the members id, login, password and last_seen_at
  login starts with `SCC_` and has 36 characters
  password has 16 hexadecimal digits
  a System with this login exists, with the hostname `host3`, the
  system_information `{"cpus":4,"arch":"x86_64"}` and no Activation

### EXAMPLE: announce_keeps_whole_seconds (of: announce-system)
GIVEN:
  the test database, on each of the three engines
WHEN:
  a client sends `POST /connect/subscriptions/systems` with the body
  `{"hostname":"host4"}` at a time that has half a second
THEN:
  the status is 201
  `GET /connect/systems/activations` with the new credentials has the
  status 200
  the registered_at and the last_seen_at of the new System have no
  fraction of a second

### EXAMPLE: announce_without_hwinfo (of: announce-system)
GIVEN:
  the test database
WHEN:
  a client sends `POST /connect/subscriptions/systems` without a body
THEN:
  the status is 201
  the new System has no hostname and the system_information `{}`

### EXAMPLE: announce_with_incomplete_profile (of: announce-system)
GIVEN:
  the test database
WHEN:
  a client sends `POST /connect/subscriptions/systems` with the body
  `{"hostname":"host3","system_profiles":{"pkgs":{"identifier":"abc","data":["a","b"]},"mods":{"identifier":"def"}}}`
THEN:
  the status is 201
  the answer has the header `X-System-Profiles-Action: clear-cache`
  the new System has one Profile, with the type `pkgs`, the identifier
  `abc` and the data `["a","b"]`

### EXAMPLE: update_changes_system (of: update-system)
GIVEN:
  the test database
WHEN:
  S1 sends `PUT /connect/systems` with the body
  `{"hostname":"newhost","hwinfo":{"cpus":8},"online_at":["2026-12-24:111111111111111111111111"]}`
THEN:
  the status is 204 and the body is empty
  S1 has the hostname `newhost`
  the system_information of S1 has `cpus` 8 and `user_agent`
  `SUSEConnect-ng/1.2`
  S1 has one SystemUptime, for the day 2026-12-24
  scc_registered_at of S1 is none

### EXAMPLE: update_with_malformed_uptime (of: update-system)
GIVEN:
  the test database
WHEN:
  S1 sends `PUT /connect/systems` with the body
  `{"hostname":"host1","online_at":["2026-12-24"]}`
THEN:
  the status is 204
  S1 has no SystemUptime
  the log has an error line `Uptime data is malformed '2026-12-24'`

### EXAMPLE: update_with_wrong_password (of: update-system)
GIVEN:
  the test database
WHEN:
  a client sends `PUT /connect/systems` with the login `SCC_s1` and the
  password `wrong`
THEN:
  the status is 401
  the body is the error
  `{"type":"error","error":"Invalid system credentials","localized_error":"Invalid system credentials"}`
  no System has changed
  no log line has the text `wrong`

### EXAMPLE: update_rotates_token (of: refresh-system-token)
GIVEN:
  the test database, and S1 has the system_token `t-old`
WHEN:
  S1 sends `PUT /connect/systems` with the header `System-Token: t-old`
  and the body `{"hostname":"host1"}`
THEN:
  the status is 204
  the answer has a header `System-Token` with a UUID that is not `t-old`
  S1 has this UUID as its system_token

### EXAMPLE: deregister_removes_system (of: deregister-system)
GIVEN:
  the test database, and S1 has the scc_system_id 9001 and one Profile
  that no other System has
WHEN:
  S1 sends `DELETE /connect/systems`
THEN:
  the status is 204
  the System 1 and its two activations do not exist
  the Profile does not exist
  a DeregisteredSystem with the scc_system_id 9001 exists

### EXAMPLE: deregister_without_credentials (of: deregister-system)
GIVEN:
  the test database
WHEN:
  a client sends `DELETE /connect/systems` without an Authorization
  header
THEN:
  the status is 401, an error
  the answer has the header `WWW-Authenticate: Basic realm="RMT API"`
  the body is the text `HTTP Basic: Access denied.` and a line break
  no System was deleted

### EXAMPLE: activations_of_system (of: list-activations)
GIVEN:
  the test database
WHEN:
  S1 sends `GET /connect/systems/activations`
THEN:
  the status is 200
  the body is a list of two objects
  the first has the id 1, the system_id 1, and regcode, name, status,
  starts_at, expires_at and type with the value null
  its service has the id 100, the name `Test_Server_x86_64` and the url
  `https://rmt.example.com/services/100?credentials=Test_Server_x86_64`

### EXAMPLE: activations_with_unknown_login (of: list-activations)
GIVEN:
  the test database
WHEN:
  a client sends `GET /connect/systems/activations` with the login
  `SCC_none` and the password `pw1`
THEN:
  the status is 401 and the body is the error M01

### EXAMPLE: show_activated_product (of: show-product)
GIVEN:
  the test database
WHEN:
  S1 sends `GET /connect/systems/products?identifier=SLES&version=15.6&arch=x86_64`
THEN:
  the status is 200
  the body has the id 100, the friendly_name `Test Server 15 SP6 x86_64`,
  free true, eula_url as empty text, product_type `base`, recommended
  false and available true
  repositories has two entries, for the repositories 200 and 201
  the url of the first is
  `https://rmt.example.com/repo/test/server/15.6/x86_64/update/`
  extensions has the products 101 and 103; the entry for 101 has
  recommended true and has the product 102 in its own extensions

### EXAMPLE: show_product_not_activated (of: show-product)
GIVEN:
  the test database
WHEN:
  S2 sends `GET /connect/systems/products?identifier=SLES&version=15.6&arch=x86_64`
THEN:
  the status is 422
  the body is the error with the message
  `The requested product 'Test Server 15 SP6 x86_64' is not activated on this system.`

### EXAMPLE: activate_base_product (of: activate-product)
GIVEN:
  the test database
WHEN:
  S2 sends `POST /connect/systems/products` with the body
  `{"identifier":"SLES","version":"15.6","arch":"x86_64","token":"CODE-TS"}`
THEN:
  the status is 201
  the body has the id 100, the name `Test_Server_x86_64`, the
  obsoleted_service_name as empty text, and the product 100
  S2 has one Activation, for the Service 100, with the Subscription 1
  scc_registered_at of S2 is none
WHEN:
  S2 sends the same request again
THEN:
  the status is 201
  S2 has still one Activation

### EXAMPLE: activate_with_dash_version (of: find-product)
GIVEN:
  the test database, with the version `15` in place of `15.6` for the
  products 100 and 101
WHEN:
  S2 sends `POST /connect/systems/products` with the body
  `{"identifier":"SLES","version":"15-0","arch":"x86_64"}`
THEN:
  the status is 201 and the product of the body has the id 100

### EXAMPLE: activate_unknown_product (of: find-product)
GIVEN:
  the test database
WHEN:
  S2 sends `POST /connect/systems/products` with the body
  `{"identifier":"NOPE","version":"1","arch":"x86_64"}`
THEN:
  the status is 422 and the body is the error with the message
  `No product found`
WHEN:
  S2 sends `POST /connect/systems/products` with the body
  `{"identifier":"SLES"}`
THEN:
  the status is 422 and the body is the error with the message
  `Required parameters are missing or empty: version, arch`

### EXAMPLE: activate_not_mirrored_product (of: check-product-ready)
GIVEN:
  the test database
WHEN:
  S1 sends `POST /connect/systems/products` with the body
  `{"identifier":"sle-ha","version":"15.6","arch":"x86_64"}`
THEN:
  the status is 422 and the body is the error with the message
  `Not all mandatory repositories are mirrored for product Test High Availability 15 SP6 x86_64. Missing Repositories (by ids): 2003. On the RMT server, the missing repositories can be enabled with: rmt-cli repos enable 2003;  rmt-cli mirror`
  S1 has no Activation for the Service 102

### EXAMPLE: activate_product_without_service (of: check-product-ready)
GIVEN:
  the test database, and the Product 103 has no Service
WHEN:
  S1 sends `POST /connect/systems/products` with the body
  `{"identifier":"sle-module-legacy","version":"15.6","arch":"x86_64"}`
THEN:
  the status is 422 and the body is the error with the message
  `No repositories found for product: Test Legacy Module 15 SP6 x86_64`

### EXAMPLE: activate_module_without_base (of: check-base-products)
GIVEN:
  the test database
WHEN:
  S2 sends `POST /connect/systems/products` with the body
  `{"identifier":"sle-module-basesystem","version":"15.6","arch":"x86_64"}`
THEN:
  the status is 422 and the body is the error with the message
  `The product you are attempting to activate (Test Basesystem Module 15 SP6 x86_64) requires one of these products to be activated first: Test Server 15 SP6 x86_64`

### EXAMPLE: activate_module_on_wrong_root (of: check-base-products)
GIVEN:
  the test database, with one more ProductExtension row (100, 111, 110),
  and S2 has an Activation for the Service 100
WHEN:
  S2 sends `POST /connect/systems/products` with the body
  `{"identifier":"sle-module-basesystem","version":"15.7","arch":"x86_64"}`
THEN:
  the status is 422 and the body is the error with the message
  `The product you are attempting to activate (Test Basesystem Module 15 SP7 x86_64) is not available on your system's base product (Test Server 15 SP6 x86_64). Test Basesystem Module 15 SP7 x86_64 is available on Test Server 15 SP7 x86_64.`

### EXAMPLE: activate_with_unknown_code (of: load-subscription)
GIVEN:
  the test database
WHEN:
  S2 sends `POST /connect/systems/products` with the body
  `{"identifier":"SLES","version":"15.6","arch":"x86_64","token":"NO-CODE"}`
THEN:
  the status is 422 and the body is the error with the message
  `No subscription found with this registration code`
  S2 has no Activation

### EXAMPLE: activate_with_expired_code (of: load-subscription)
GIVEN:
  the test database
WHEN:
  S2 sends `POST /connect/systems/products` with the body
  `{"identifier":"SLES","version":"15.6","arch":"x86_64","token":"CODE-OLD"}`
THEN:
  the status is 422 and the body is the error with the message
  `The subscription with the provided Registration Code is expired`

### EXAMPLE: activate_product_outside_subscription (of: load-subscription)
GIVEN:
  the test database, and the Repository 203 is fully mirrored
WHEN:
  S1 sends `POST /connect/systems/products` with the body
  `{"identifier":"sle-ha","version":"15.6","arch":"x86_64","token":"CODE-TS"}`
THEN:
  the status is 422 and the body is the error with the message
  `The subscription with the provided Registration Code does not include the requested product 'Test High Availability 15 SP6 x86_64'`

### EXAMPLE: activate_for_deleted_system (of: activate-product)
GIVEN:
  the test database, and another request deletes S2 after
  authenticate-system of this request and before its step 6
WHEN:
  S2 sends `POST /connect/systems/products` with the body
  `{"identifier":"SLES","version":"15.6","arch":"x86_64"}`
THEN:
  the status is 422
  the body is `{"errors":"The system is not valid or no longer exists"}`,
  the error system_gone

### EXAMPLE: upgrade_replaces_predecessor (of: upgrade-product)
GIVEN:
  the test database
WHEN:
  S1 sends `PUT /connect/systems/products` with the body
  `{"identifier":"SLES","version":"15.7","arch":"x86_64"}`
THEN:
  the status is 201
  the body has the id 110 and the obsoleted_service_name
  `Test_Server_x86_64`
  S1 has an Activation for the Service 110 and none for the Service 100
  S1 has still its Activation for the Service 101

### EXAMPLE: upgrade_to_unknown_product (of: upgrade-product)
GIVEN:
  the test database
WHEN:
  S1 sends `PUT /connect/systems/products` with the body
  `{"identifier":"SLES","version":"99","arch":"x86_64"}`
THEN:
  the status is 422 and the body is the error with the message
  `No product found`
  the activations of S1 are unchanged

### EXAMPLE: deactivate_module (of: deactivate-product)
GIVEN:
  the test database
WHEN:
  S1 sends `DELETE /connect/systems/products` with the body
  `{"identifier":"sle-module-basesystem","version":"15.6","arch":"x86_64"}`
THEN:
  the status is 200
  the body has the id 101 and the name `Test_Basesystem_Module_x86_64`
  S1 has no Activation for the Service 101

### EXAMPLE: deactivate_base_product (of: deactivate-product)
GIVEN:
  the test database
WHEN:
  S1 sends `DELETE /connect/systems/products` with the body
  `{"identifier":"SLES","version":"15.6","arch":"x86_64"}`
THEN:
  the status is 422 and the body is the error with the message
  `The product "Test Server" is a base product and cannot be deactivated`

### EXAMPLE: deactivate_product_with_dependents (of: deactivate-product)
GIVEN:
  the test database, and S1 also has an Activation for the Service 102
WHEN:
  S1 sends `DELETE /connect/systems/products` with the body
  `{"identifier":"sle-module-basesystem","version":"15.6","arch":"x86_64"}`
THEN:
  the status is 422 and the body is the error with the message
  `Cannot deactivate the product "Test Basesystem Module". Other activated products depend upon it.`

### EXAMPLE: deactivate_product_not_activated (of: deactivate-product)
GIVEN:
  the test database
WHEN:
  S1 sends `DELETE /connect/systems/products` with the body
  `{"identifier":"sle-module-legacy","version":"15.6","arch":"x86_64"}`
THEN:
  the status is 422 and the body is the error with the message
  `Test Legacy Module is not yet activated on the system.`

### EXAMPLE: deactivate_with_api_version_3 (of: route-request)
GIVEN:
  the test database
WHEN:
  S1 sends `DELETE /connect/systems/products` with the header
  `Accept: application/vnd.scc.suse.com.v3+json`
THEN:
  the status is 404, the error no_route
  the activations of S1 are unchanged

### EXAMPLE: synchronize_removes_other_products (of: synchronize-products)
GIVEN:
  the test database
WHEN:
  S1 sends `POST /connect/systems/products/synchronize` with the body
  `{"products":[{"identifier":"SLES","version":"15.6","arch":"x86_64"}]}`
THEN:
  the status is 200
  the body is a list with one product, the id 100
  S1 has an Activation for the Service 100 and none for the Service 101

### EXAMPLE: synchronize_without_products (of: synchronize-products)
GIVEN:
  the test database
WHEN:
  S1 sends `POST /connect/systems/products/synchronize` with the body
  `{}`
THEN:
  the status is 400, the error missing_products
  the activations of S1 are unchanged

### EXAMPLE: online_migration_to_next_version (of: online-migrations)
GIVEN:
  the test database
WHEN:
  S1 sends `POST /connect/systems/products/migrations` with the body
  `{"installed_products":[{"identifier":"SLES","version":"15.6","arch":"x86_64"},{"identifier":"sle-module-basesystem","version":"15.6","arch":"x86_64"}]}`
THEN:
  the status is 200
  the body is a list with one migration
  the migration has two items, in this order: identifier `SLES` with
  version `15.7` and base true, then identifier `sle-module-basesystem`
  with version `15.7` and base false
  both items have available true and shortname as empty text

### EXAMPLE: online_migration_without_parameter (of: online-migrations)
GIVEN:
  the test database
WHEN:
  S1 sends `POST /connect/systems/products/migrations` with the body
  `{}`
THEN:
  the status is 422 and the body is the error with the message
  `Required parameters are missing or empty: installed_products`

### EXAMPLE: migration_of_product_not_activated (of: migration-paths)
GIVEN:
  the test database
WHEN:
  S2 sends `POST /connect/systems/products/migrations` with the body
  `{"installed_products":[{"identifier":"SLES","version":"15.6","arch":"x86_64"}]}`
THEN:
  the status is 422 and the body is the error with the message
  `The requested products 'Test Server 15 SP6 x86_64' are not activated on the system.`

### EXAMPLE: migration_without_base_product (of: migration-paths)
GIVEN:
  the test database
WHEN:
  S1 sends `POST /connect/systems/products/migrations` with the body
  `{"installed_products":[{"identifier":"sle-module-basesystem","version":"15.6","arch":"x86_64"}]}`
THEN:
  the status is 422 and the body is the error with the message
  `No base product found.`

### EXAMPLE: migration_blocked_by_extension (of: migration-paths)
GIVEN:
  the test database, and S1 also has an Activation for the Service 103
WHEN:
  S1 sends `POST /connect/systems/products/migrations` with the three
  products 100, 101 and 103 as installed_products
THEN:
  the status is 422
  the body is the error with the message M18; its third line is
  `The product(s) are 'Test Legacy Module 15 SP6 x86_64'. ` and its last
  line is `SUSEConnect -d -p sle-module-legacy/15.6/x86_64`

### EXAMPLE: offline_migration_to_target (of: offline-migrations)
GIVEN:
  the test database, with one more Product 120 (SLES, 16.0, x86_64,
  base, name `Test Server`, friendly_version `16.0`) that has a fully
  mirrored mandatory repository, and a ProductPredecessor row of the
  kind offline, 100 before 120
WHEN:
  S1 sends `POST /connect/systems/products/offline_migrations` with the
  body
  `{"installed_products":[{"identifier":"SLES","version":"15.6","arch":"x86_64"}],"target_base_product":{"identifier":"SLES","version":"16.0","arch":"x86_64"}}`
THEN:
  the status is 200
  the body is a list with one migration, with the one item identifier
  `SLES`, version `16.0`

### EXAMPLE: offline_migration_without_target (of: offline-migrations)
GIVEN:
  the test database
WHEN:
  S1 sends `POST /connect/systems/products/offline_migrations` with the
  body
  `{"installed_products":[{"identifier":"SLES","version":"15.6","arch":"x86_64"}]}`
THEN:
  the status is 422 and the body is the error with the message
  `Required parameters are missing or empty: target_base_product`

### EXAMPLE: products_of_registration_code (of: list-subscription-products)
GIVEN:
  the test database
WHEN:
  a client sends `GET /connect/subscriptions/products?identifier=SLES&version=15.7`
  with the header `Authorization: Token token=CODE-TS`
THEN:
  the status is 200
  the body is a list with one product, the id 110
WHEN:
  a client sends the same request with the code `CODE-OLD`
THEN:
  the status is 200, because the status of the Subscription 2 is ACTIVE

### EXAMPLE: products_of_unknown_code (of: authenticate-subscription)
GIVEN:
  the test database
WHEN:
  a client sends `GET /connect/subscriptions/products` with the header
  `Authorization: Token token=NO-CODE`
THEN:
  the status is 401 and the body is the error with the message
  `Unknown Registration Code.`
  the log has the line `<6>INFO: Token authentication with invalid regcode`
  no log line has the text `NO-CODE`
WHEN:
  a client sends the same request with the code `CODE-NEW`
THEN:
  the status is 401 and the body is the error with the message
  `Not yet activated Registration Code. Visit https://scc.suse.com to activate it.`
  the log has the line
  `<6>INFO: Token authentication with not activated regcode`
  no log line has the text `CODE-NEW`

### EXAMPLE: registration_code_in_no_log_line (of: authenticate-subscription)
GIVEN:
  the test database
WHEN:
  a client sends `GET /connect/subscriptions/products?identifier=SLES&version=15.7`
  with the header `Authorization: Token token=CODE-TS`
THEN:
  the status is 200
  the log has the line `<6>INFO: Authenticated with token`
  no log line has the text `CODE-TS`

### EXAMPLE: products_without_code (of: list-subscription-products)
GIVEN:
  the test database
WHEN:
  a client sends `GET /connect/subscriptions/products` without an
  Authorization header
THEN:
  the status is 401, an error
  the answer has the header `WWW-Authenticate: Token realm="Application"`
  the body is the text `HTTP Token: Access denied.` and a line break

### EXAMPLE: installer_repositories (of: list-installer-repositories)
GIVEN:
  the test database
WHEN:
  a client sends `GET /connect/repositories/installer?identifier=SLES&version=15.6&arch=x86_64`
  without credentials
THEN:
  the status is 200
  the body is a list with one entry: the id 201, the name
  `Test-Server-15.6-Installer-Updates`, the url
  `https://rmt.example.com/repo/test/server/15.6/x86_64/installer/`,
  enabled false and autorefresh true

### EXAMPLE: installer_repositories_unknown_product (of: list-installer-repositories)
GIVEN:
  the test database
WHEN:
  a client sends `GET /connect/repositories/installer?identifier=NOPE&version=1&arch=x86_64`
THEN:
  the status is 422 and the body is the error with the message
  `No product found on RMT for: NOPE 1 x86_64`

### EXAMPLE: service_index_for_client (of: service-index)
GIVEN:
  the test database
WHEN:
  a client sends `GET /services/100` with the header
  `User-Agent: curl/8.0` and without credentials
THEN:
  the status is 200 and the content type is application/xml
  the body is
  `<repoindex ttl="86400"><repo url="https://rmt.example.com/repo/test/server/15.6/x86_64/update/" alias="Test-Server-15.6-Updates" name="Test-Server-15.6-Updates" autorefresh="true" enabled="true"/></repoindex>`
  the repository 201 is not in the index, because it has installer
  updates

### EXAMPLE: service_index_for_zypper (of: service-index)
GIVEN:
  the test database
WHEN:
  a client sends `GET /services/100?credentials=Test_Server_x86_64` with
  the header `User-Agent: ZYpp 17.31.8 (curl 8.0.1)` and the credentials
  of S1
THEN:
  the status is 200
  last_seen_at of S1 is the time of the request
  system_information of S1 is unchanged
WHEN:
  a client sends the same request without credentials
THEN:
  the status is 401, the error no_credentials

### EXAMPLE: service_index_unknown_service (of: service-index)
GIVEN:
  the test database
WHEN:
  a client sends `GET /services/999` with the header
  `User-Agent: curl/8.0`
THEN:
  the status is 404 and the content type is application/xml
  the body has the element `error` with the text
  `Requested service not found`

### EXAMPLE: service_index_with_redirected_repository (of: render-product)
GIVEN:
  the test database, and Configuration.mirroring.redirect_repo_hosts is
  the list with the one entry `example.com`
WHEN:
  a client sends `GET /services/100` with the header
  `User-Agent: curl/8.0`
THEN:
  the status is 200
  the url of the repository in the index is
  `https://updates.example.com/test/server/15.6/x86_64/update/`

### EXAMPLE: legacy_index_of_system (of: legacy-service-index)
GIVEN:
  the test database
WHEN:
  S1 sends `GET /repo/repoindex.xml`
THEN:
  the status is 200
  the element `repoindex` has no attribute and three elements `repo`,
  for the repositories 200, 201 and 202
  the url of the first is
  `https://rmt.example.com/repo/test/server/15.6/x86_64/update/?credentials=SMT-http_rmt_example_com`

### EXAMPLE: legacy_index_without_credentials (of: legacy-service-index)
GIVEN:
  the test database
WHEN:
  a client sends `GET /repo/repoindex.xml` without credentials
THEN:
  the status is 401, the error no_credentials

### EXAMPLE: health_check (of: health-status)
GIVEN:
  the server runs and the database is not available
WHEN:
  a client sends `GET /api/health/status`
THEN:
  the status is 200 and the body is `{"state":"online"}`

### EXAMPLE: static_file_from_public_directory (of: static-files)
GIVEN:
  the PublicDirectory has the file `tools/rmt-client-setup`
WHEN:
  a client sends `GET /tools/rmt-client-setup`
THEN:
  the status is 200 and the body is the content of the file
WHEN:
  a client sends `GET /tools/missing`
THEN:
  the status is 404, the error not_found
WHEN:
  a client sends `GET /repo/../../etc/rmt.conf`
THEN:
  the status is 404, the error not_found

### EXAMPLE: static_file_with_public_argument (of: static-files)
GIVEN:
  the directory `/tmp/rmt-public` has the file `tools/hello.txt` with
  the content `hello`
  a configuration file `/tmp/rmt.conf` for the test database
WHEN:
  the command
  `rmt-server config=/tmp/rmt.conf listen=127.0.0.1:4224 public=/tmp/rmt-public`
  runs, and a client sends `GET http://127.0.0.1:4224/tools/hello.txt`
THEN:
  the status is 200 and the body is `hello`

### EXAMPLE: metrics_disabled (of: export-metrics)
GIVEN:
  Configuration.scc.metrics.enabled is false
WHEN:
  a client sends `GET /metrics` to the server
THEN:
  the status is 404, the error not_found

### EXAMPLE: login_in_other_case (of: authenticate-system)
GIVEN:
  the test database, on each of the three engines
WHEN:
  a client sends `GET /connect/systems/activations` with the login
  `scc_S1` and the password `pw1`
THEN:
  the status is 200
  the body lists the activations of S1

### EXAMPLE: password_in_other_case (of: authenticate-system)
GIVEN:
  the test database, on each of the three engines
WHEN:
  a client sends `GET /connect/systems/activations` with the login
  `SCC_s1` and the password `PW1`
THEN:
  the status is 401
  the body is the error
  `{"type":"error","error":"Invalid system credentials","localized_error":"Invalid system credentials"}`

### EXAMPLE: token_in_other_case (of: authenticate-system)
GIVEN:
  the test database, on each of the three engines, and S1 has the
  system_token `t-1`
WHEN:
  a client sends `GET /connect/systems/activations` with the
  credentials of S1 and the header `System-Token: T-1`
THEN:
  the status is 422, the error token_conflict
  the body is `{"status":422,"error":"Unprocessable Content"}`
  the database has no new System

### EXAMPLE: token_in_no_log_line (of: authenticate-system)
GIVEN:
  the test database, and S1 has the system_token `t-1`
WHEN:
  a client sends `GET /connect/systems/activations` with the
  credentials of S1 and the header `System-Token: t-1`
THEN:
  the status is 200
  the log has the line
  `<6>INFO: System with login "SCC_s1" authenticated with token`
  no log line has the text `t-1`

### EXAMPLE: clone_gets_own_system (of: authenticate-system)
GIVEN:
  the test database, and S1 has the system_token `t-1`
WHEN:
  a client sends `GET /connect/systems/activations` with the
  credentials of S1 and the header `System-Token: t-2`
THEN:
  the status is 200
  a new System exists with the login `SCC_s1`, the password `pw1`, the
  system_token `t-2` and activations for the services 100 and 101
  the body lists the activations of the new System
  the answer has the header `System-Token: t-2`
  the System 1 has still the system_token `t-1`

### EXAMPLE: old_client_without_token_header (of: authenticate-system)
GIVEN:
  the test database
WHEN:
  S1 sends `GET /connect/systems/activations` without a header
  `System-Token`
THEN:
  the status is 200
  the answer has no header `System-Token`
  last_seen_at of S1 is the time of the request
WHEN:
  S1 sends the same request one minute later
THEN:
  last_seen_at of S1 is still the time of the first request

### EXAMPLE: basic_credentials_missing (of: authenticate-system)
GIVEN:
  the test database
WHEN:
  a client sends `GET /connect/systems/activations` with the header
  `Authorization: Bearer abc`
THEN:
  the status is 401, the error no_credentials

### EXAMPLE: profiles_shared_between_systems (of: store-profiles)
GIVEN:
  the test database, and S1 has the Profile (type `pkgs`, identifier
  `abc`, data `["a"]`)
WHEN:
  S2 sends `PUT /connect/systems` with the body
  `{"hostname":"host2","system_profiles":{"pkgs":{"identifier":"abc"}}}`
THEN:
  the status is 204 and the answer has no header
  `X-System-Profiles-Action`
  one Profile with the type `pkgs` and the identifier `abc` exists, and
  S1 and S2 both have it
WHEN:
  S2 sends `PUT /connect/systems` with the body
  `{"hostname":"host2","system_profiles":{"pkgs":{"identifier":"xyz"}}}`
THEN:
  the status is 204
  the answer has the header `X-System-Profiles-Action: clear-cache`
  S2 has still the Profile `abc`

### EXAMPLE: profiles_storage_failure (of: store-profiles)
GIVEN:
  the test database, and the database refuses every write to the table
  profiles
WHEN:
  S2 sends `PUT /connect/systems` with the body
  `{"hostname":"host2","system_profiles":{"pkgs":{"identifier":"abc","data":["a"]}}}`
THEN:
  the status is 204
  the answer has the header `X-System-Profiles-Action: clear-cache`
  the log has a warning line for the error storage_failed
  S2 has the hostname `host2`

### EXAMPLE: body_is_not_json (of: route-request)
GIVEN:
  the test database
WHEN:
  S1 sends `PUT /connect/systems` with the content type
  `application/json` and the body `{"hostname":`
THEN:
  the status is 400, the error bad_body

### EXAMPLE: server_starts_and_stops (of: serve)
GIVEN:
  a configuration file `/tmp/rmt.conf` for the test database
WHEN:
  the command `rmt-server config=/tmp/rmt.conf listen=127.0.0.1:4224`
  runs
THEN:
  the first log line is `<6>INFO: RMT version ` followed by the Version
  of this specification
  `GET http://127.0.0.1:4224/api/health/status` has the status 200
WHEN:
  the process gets the signal SIGTERM
THEN:
  the process ends with the exit code 0

### EXAMPLE: server_database_connection_limit (of: serve)
GIVEN:
  the test database
  a configuration file `/tmp/rmt.conf` for the test database with
  web_server.workers 1, web_server.max_threads 4 and database.pool 2
  the server runs with `config=/tmp/rmt.conf listen=127.0.0.1:4224`
WHEN:
  8 clients send
  `GET http://127.0.0.1:4224/connect/repositories/installer?identifier=SLES&version=15.6&arch=x86_64`
  at the same time
THEN:
  every client gets the status 200
  the database server never has more than 2 connections of the server
  at the same time
  with SQLite 3, where no database server exists, only the status is
  compared

### EXAMPLE: server_port_from_environment (of: serve)
GIVEN:
  a configuration file `/tmp/rmt.conf` for the test database
  the environment variable `PORT` is `4300`
WHEN:
  the command `rmt-server config=/tmp/rmt.conf` runs
THEN:
  `GET http://127.0.0.1:4300/api/health/status` has the status 200
WHEN:
  the command `rmt-server config=/tmp/rmt.conf listen=127.0.0.1:4301`
  runs with the same variable
THEN:
  `GET http://127.0.0.1:4301/api/health/status` has the status 200
  the process does not listen on the port 4300

### EXAMPLE: server_with_wrong_port_variable (of: serve)
GIVEN:
  a configuration file `/tmp/rmt.conf` for the test database
  the environment variable `PORT` is `abc`
WHEN:
  the command `rmt-server config=/tmp/rmt.conf` runs
THEN:
  exit_code = 2
  stderr contains `PORT` and `abc`

### EXAMPLE: server_with_unknown_argument (of: serve)
GIVEN:
  nothing
WHEN:
  the command `rmt-server --port 80` runs
THEN:
  exit_code = 2
  stderr contains `--port`

### EXAMPLE: configuration_file_missing (of: load-configuration)
GIVEN:
  no file `/tmp/none.conf`
WHEN:
  the command `rmt-server config=/tmp/none.conf` runs
THEN:
  exit_code = 2
  stderr contains `Cannot read the configuration file /tmp/none.conf.`

### EXAMPLE: configuration_from_test_root (of: load-configuration)
GIVEN:
  the user of the process is not root
  the environment variable `RMT_TEST_ROOT` is `/tmp/rmt-root`
  the file `/tmp/rmt-root/etc/rmt.conf` has the settings of the test
  database
  the directory `/tmp/rmt-root/usr/share/rmt/public` has the file
  `tools/hello.txt` with the content `hello`
WHEN:
  the command `rmt-server listen=127.0.0.1:4224` runs, and a client
  sends `GET http://127.0.0.1:4224/tools/hello.txt`
THEN:
  the status is 200 and the body is `hello`
WHEN:
  the command `rmt-server config=/tmp/none.conf` runs with the same
  variable, and no file `/tmp/none.conf` exists
THEN:
  exit_code = 2
  stderr contains `Cannot read the configuration file /tmp/none.conf.`

### EXAMPLE: test_root_ignored_for_root (of: load-configuration)
GIVEN:
  the process starts as the user root
  the environment variable `RMT_TEST_ROOT` is `/tmp/rmt-root`, and the
  file `/tmp/rmt-root/etc/rmt.conf` has the settings of the test
  database
  the host has no file `/etc/rmt.conf`
WHEN:
  the command `rmt-server database-setup` runs
THEN:
  exit_code = 2
  stderr contains `Cannot read the configuration file /etc/rmt.conf.`

### EXAMPLE: configuration_unknown_adapter (of: load-configuration)
GIVEN:
  a configuration file `/tmp/rmt.conf` with `adapter: oracle` in the
  section `database`
WHEN:
  the command `rmt-server config=/tmp/rmt.conf` runs
THEN:
  exit_code = 2
  stderr contains `Unknown database adapter oracle. Use mysql2, postgresql or sqlite3.`

### EXAMPLE: configuration_sqlite_relative_path (of: load-configuration)
GIVEN:
  a configuration file `/tmp/rmt.conf` with `adapter: sqlite3` and
  `database: rmt.sqlite3`
WHEN:
  the command `rmt-server config=/tmp/rmt.conf` runs
THEN:
  exit_code = 2
  stderr contains `The database file rmt.sqlite3 is not an absolute path.`

### EXAMPLE: configuration_bad_port (of: load-configuration)
GIVEN:
  a configuration file `/tmp/rmt.conf` with `adapter: postgresql` and
  `port: 70000` in the section `database`
WHEN:
  the command `rmt-server config=/tmp/rmt.conf` runs
THEN:
  exit_code = 2
  stderr contains `The database port 70000 is not a number from 1 to 65535.`

### EXAMPLE: configuration_defaults (of: load-configuration)
GIVEN:
  a configuration file with the one section `database`, with database
  `rmt` and username `rmt`
WHEN:
  the server reads the file
THEN:
  database.host is `localhost`, database.adapter is `mysql2` and
  database.pool is 5
  database.port and database.socket have no value
  web_server.workers is 2, and system tokens are in use
  metrics are not enabled
WHEN:
  the server reads a file with the text `- a` as its content
THEN:
  the result is the error malformed

### EXAMPLE: database_setup_mariadb_socket (of: database-setup)
GIVEN:
  a MariaDB server without the database `rmt`. It has the socket file
  `/tmp/rmt-test/mysql.sock` and listens on no TCP port.
  a configuration file with `adapter: mysql2`, `host: localhost` and
  `socket: /tmp/rmt-test/mysql.sock`
WHEN:
  the command `rmt-server database-setup` runs
THEN:
  exit_code = 0
  the database `rmt` exists on that server

### EXAMPLE: database_setup_mariadb_localhost_with_port (of: database-setup)
GIVEN:
  a MariaDB server without the database `rmt`. It listens on
  `127.0.0.1` at the port 3307. The file `/run/mysql/mysql.sock` does
  not exist.
  a configuration file with `adapter: mysql2`, `host: localhost` and
  `port: 3307`
WHEN:
  the command `rmt-server database-setup` runs
THEN:
  exit_code = 0
  the database `rmt` exists on that server

### EXAMPLE: database_setup_postgresql_socket (of: database-setup)
GIVEN:
  a PostgreSQL server without the database `rmt`. It has the socket
  file `/tmp/rmt-test/.s.PGSQL.5433` and listens on no TCP port.
  a configuration file with `adapter: postgresql`,
  `host: /tmp/rmt-test` and `port: 5433`
WHEN:
  the command `rmt-server database-setup` runs
THEN:
  exit_code = 0
  the database `rmt` exists on that server

### EXAMPLE: database_setup_postgresql (of: database-setup)
GIVEN:
  a PostgreSQL server without the database `rmt`, and a configuration
  file with `adapter: postgresql` that names it
WHEN:
  the command `rmt-server database-setup` runs
THEN:
  exit_code = 0
  the database `rmt` exists with every table of TYPES
  the table schema_migrations has 41 rows, one for each schema version
WHEN:
  the command runs again
THEN:
  exit_code = 0
  the database is not changed

### EXAMPLE: database_setup_sqlite (of: database-setup)
GIVEN:
  the directory `/tmp/t` exists and is empty
  a configuration file with `adapter: sqlite3` and
  `database: /tmp/t/rmt.sqlite3`
WHEN:
  the command `rmt-server database-setup` runs
THEN:
  exit_code = 0
  the file `/tmp/t/rmt.sqlite3` exists with the mode 0640
  the database has every table of TYPES
  the table schema_migrations has 41 rows, one for each schema version

### EXAMPLE: database_setup_sqlite_without_directory (of: database-setup)
GIVEN:
  the directory `/tmp/none` does not exist
  a configuration file with `adapter: sqlite3` and
  `database: /tmp/none/rmt.sqlite3`
WHEN:
  the command `rmt-server database-setup` runs
THEN:
  exit_code = 1
  stderr contains one line with the message of the database

### EXAMPLE: database_setup_on_empty_server (of: database-setup)
GIVEN:
  a MariaDB server without the database `rmt`, and a configuration file
  that names it
WHEN:
  the command `rmt-server database-setup` runs
THEN:
  exit_code = 0
  the database `rmt` exists with every table of TYPES
  the table schema_migrations has 41 rows, one for each schema version
WHEN:
  the command runs again
THEN:
  exit_code = 0 and the database is unchanged

### EXAMPLE: database_setup_of_release_3_2_0 (of: database-setup)
GIVEN:
  a MariaDB database that RMT 3.2.0 at the tag `v3.2.0` made. Its table
  schema_migrations has the versions of the steps 1 to 39.
  the Profile P1 has the data `abc`, and the Profile P2 has the data
  `{"a":1}`
  the System A has no last_seen_at and the created_at
  2026-10-01T08:00:00Z
WHEN:
  the command `rmt-server database-setup` runs
THEN:
  exit_code = 0
  stdout has the two lines `Schema step 20261127120000 applied.` and
  `Schema step 20261215164012 applied.`, in this order
  the data of P1 is `"abc"`, and the data of P2 is `{"a":1}`
  last_seen_at of A is 2026-10-01T08:00:00Z
  the table schema_migrations has all 41 versions
WHEN:
  the command runs again
THEN:
  exit_code = 0
  stdout has no line, and the database is not changed

### EXAMPLE: database_setup_of_rmt_2_28 (of: database-setup)
GIVEN:
  a MariaDB database that RMT 2.28 made. Its table schema_migrations
  has the versions of the steps 1 to 36 and the two versions
  `20260618151105` and `20260618160300`.
WHEN:
  the command `rmt-server database-setup` runs
THEN:
  exit_code = 0
  stdout has five lines, for the steps 37 to 41 in this order. The
  first line is `Schema step 20260626153118 applied.`
  the table schema_migrations has 43 rows: the 41 versions and the two
  versions of RMT 2.28

### EXAMPLE: database_setup_fills_gaps (of: database-setup)
GIVEN:
  a MariaDB database that RMT 2.25 made. Its table schema_migrations
  has the versions of the steps 1 to 32, 35 and 36. The database has no
  table profiles and no table system_profiles.
WHEN:
  the command `rmt-server database-setup` runs
THEN:
  exit_code = 0
  stdout has seven lines, for the steps 33, 34, 37, 38, 39, 40 and 41
  in this order
  the tables profiles and system_profiles exist
  the table systems has no column proxy_byos
  the table schema_migrations has all 41 versions

### EXAMPLE: database_setup_makes_friendly_ids (of: database-setup)
GIVEN:
  a MariaDB database that RMT 2.4.0 made. Its table schema_migrations
  has the versions of the steps 1 to 7.
  four repositories with the ids 1 to 4:
  1: scc_id 2707, name `SLES15-Pool`
  2: no scc_id, name `My Repo`
  3: no scc_id, name `My  Repo!`
  4: no scc_id, name `+++`
WHEN:
  the command `rmt-server database-setup` runs
THEN:
  exit_code = 0
  the friendly_id of repository 1 is `2707`, of repository 2 `my-repo`,
  and of repository 3 `my-repo-1`
  repository 4 has no friendly_id
  the table schema_migrations has all 41 versions

### EXAMPLE: database_setup_moves_hardware_information (of: database-setup)
GIVEN:
  a MariaDB database that RMT 2.13 made. Its table schema_migrations
  has the versions of the steps 1 to 22.
  the System A has a row in hw_infos. The row has cpus 2, sockets 1,
  an empty text as hypervisor and the arch `x86_64`. It has the uuid
  `f0cbec5c-4fc5-4d86-b0a4-b3e4b2a8a7a1`, no cloud_provider and the
  instance_data `<document>i-1</document>`.
  the System B has no row in hw_infos
WHEN:
  the command `rmt-server database-setup` runs
THEN:
  exit_code = 0
  system_information of A is a JSON object with these members: cpus 2,
  sockets 1, hypervisor null, arch "x86_64", uuid
  "f0cbec5c-4fc5-4d86-b0a4-b3e4b2a8a7a1" and cloud_provider null
  instance_data of A is `<document>i-1</document>`, and proxy_byos_mode
  of A is 1
  B has no system_information and no instance_data, and
  proxy_byos_mode of B is 0
  the table hw_infos still has the row of A

### EXAMPLE: database_setup_deletes_obsolete_product (of: database-setup)
GIVEN:
  a MariaDB database that RMT 2.23 made. Its table schema_migrations
  has the versions of the steps 1 to 32.
  the Product 2934 has the name
  `SUSE Linux Enterprise Server for SAP Applications` and a Service
  the System A has an Activation of that Service, and scc_registered_at
  of A is 2025-06-01T08:00:00Z
  the Product 2938 has the name `Another Product`
WHEN:
  the command `rmt-server database-setup` runs
THEN:
  exit_code = 0
  the database has no Product 2934 and no Service of it
  A has no Activation, and scc_registered_at of A is none
  the Product 2938 is still there

### EXAMPLE: database_setup_unknown_version (of: database-setup)
GIVEN:
  a MariaDB database with all 41 versions. Its table schema_migrations
  also has the version `20270301120000`.
WHEN:
  the command `rmt-server database-setup` runs
THEN:
  exit_code = 1
  stderr contains
  `The database has the schema version 20270301120000, which this server does not know.`
  the database is not changed

### EXAMPLE: database_setup_incomplete_postgresql (of: database-setup)
GIVEN:
  a PostgreSQL database with the tables of TYPES. Its table
  schema_migrations has the versions of the steps 1 to 40.
WHEN:
  the command `rmt-server database-setup` runs
THEN:
  exit_code = 1
  stderr contains
  `The schema versions of the database are not complete, and this server cannot update it.`
  the database is not changed

### EXAMPLE: database_setup_tables_without_versions (of: database-setup)
GIVEN:
  a MariaDB database with the table systems and without the table
  schema_migrations
WHEN:
  the command `rmt-server database-setup` runs
THEN:
  exit_code = 1
  stderr contains
  `The schema versions of the database are not complete, and this server cannot update it.`
  the database is not changed

### EXAMPLE: database_setup_step_fails (of: database-setup)
GIVEN:
  a MariaDB database that RMT 2.25 made. Its table schema_migrations
  has the versions of the steps 1 to 32, 35 and 36.
  a person created a table with the name profiles in that database
WHEN:
  the command `rmt-server database-setup` runs
THEN:
  exit_code = 1
  stderr has a line that starts with
  `The schema step 20251106161700 failed: `
  stdout has no line
  the table schema_migrations has the same rows as before

### EXAMPLE: database_setup_while_another_runs (of: database-setup)
GIVEN:
  a MariaDB database `rmt` that RMT 3.2.0 at the tag `v3.2.0` made
  another session of the database server has the named lock
  `1621337978320771095`
WHEN:
  the command `rmt-server database-setup` runs
THEN:
  exit_code = 1
  stderr contains `Another process sets up this database.`
  the database is not changed

### EXAMPLE: database_copy_mariadb_to_postgresql (of: database-copy)
GIVEN:
  `source.conf` is the configuration file of a MariaDB database with
  the rows of the test database
  `target.conf` is the configuration file of a PostgreSQL database that
  does not exist. Its user can create it.
WHEN:
  the command `rmt-server database-copy config=target.conf from=source.conf`
  runs
THEN:
  exit_code = 0
  stdout has 16 lines. The first line is
  `Rows copied from the table products: 7`. The ninth line is
  `Rows copied from the table systems: 2`. The last line is
  `The copy is complete.`
  the PostgreSQL database has every table of TYPES and all 41 schema
  versions
  every table of the list of database-copy has the same rows in both
  databases
  the System S1 has the id 1 in the target, and its two activations
  have the ids 1 and 2
  the MariaDB database is not changed
WHEN:
  a server then starts with `config=target.conf`, and a client sends
  `POST /connect/subscriptions/systems` with the body
  `{"hostname":"host3"}`
THEN:
  the status is 201
  the new System has an id above 2

### EXAMPLE: database_copy_to_sqlite (of: database-copy)
GIVEN:
  `source.conf` names a MariaDB database with the rows of the test
  database
  `target.conf` names the SQLite 3 file `new.sqlite3` in an empty
  directory. The user of the process can write to that directory.
WHEN:
  the command `rmt-server database-copy config=target.conf from=source.conf`
  runs
THEN:
  exit_code = 0
  the file `new.sqlite3` exists, has the mode 0640 and belongs to the
  user of the process
  every table of the list of database-copy has the same rows in both
  databases

### EXAMPLE: database_copy_sqlite_to_mariadb (of: database-copy)
GIVEN:
  `source.conf` names an SQLite 3 file with the rows of the test
  database
  `target.conf` names a MariaDB database on which database-setup ran.
  It has no row.
WHEN:
  the command `rmt-server database-copy config=target.conf from=source.conf`
  runs
THEN:
  exit_code = 0
  every table of the list of database-copy has the same rows in both
  databases
  system_information of S1 in the target is the JSON object
  `{"cpus":2}`

### EXAMPLE: database_copy_on_one_mariadb_server (of: database-copy)
GIVEN:
  `source.conf` names the MariaDB database `rmt` with the rows of the
  test database
  `target.conf` names the database `rmt2` on the same MariaDB server.
  It does not exist.
WHEN:
  the command `rmt-server database-copy config=target.conf from=source.conf`
  runs
THEN:
  exit_code = 0
  every table of the list of database-copy has the same rows in `rmt`
  and in `rmt2`

### EXAMPLE: database_copy_target_not_empty (of: database-copy)
GIVEN:
  `source.conf` names a database with the rows of the test database
  `target.conf` names a database on which database-setup ran. It has
  one Product and no other row.
WHEN:
  the command `rmt-server database-copy config=target.conf from=source.conf`
  runs
THEN:
  exit_code = 1
  stderr contains
  `The target database has rows in the table products. The copy needs an empty database.`
  no database is changed

### EXAMPLE: database_copy_source_with_older_schema (of: database-copy)
GIVEN:
  `source.conf` names a MariaDB database that RMT 3.2.0 at the tag
  `v3.2.0` made. It has the schema versions of the steps 1 to 39 of
  database-setup.
  `target.conf` names a PostgreSQL database that does not exist
WHEN:
  the command `rmt-server database-copy config=target.conf from=source.conf`
  runs
THEN:
  exit_code = 1
  stderr contains
  `The source database does not have the schema of this server. Run this first: rmt-server database-setup config=source.conf`
  the PostgreSQL database does not exist
  the MariaDB database is not changed
WHEN:
  the command `rmt-server database-setup config=source.conf` runs, and
  then the first command runs again
THEN:
  both exit codes are 0
  every table of the list of database-copy has the same rows in both
  databases

### EXAMPLE: database_copy_target_with_older_schema (of: database-copy)
GIVEN:
  `source.conf` names a PostgreSQL database with the rows of the test
  database
  `target.conf` names a MariaDB database that RMT 2.28 made
WHEN:
  the command `rmt-server database-copy config=target.conf from=source.conf`
  runs
THEN:
  exit_code = 1
  stderr contains
  `The target database is not new and does not have the schema of this server.`
  no database is changed

### EXAMPLE: database_copy_same_database (of: database-copy)
GIVEN:
  `source.conf` and `target.conf` have the same section `database`
WHEN:
  the command `rmt-server database-copy config=target.conf from=source.conf`
  runs
THEN:
  exit_code = 2
  stderr contains `The source and the target are the same database.`
  the database is not changed

### EXAMPLE: database_copy_without_from (of: database-copy)
GIVEN:
  the test database
WHEN:
  the command `rmt-server database-copy` runs
THEN:
  exit_code = 2
  stderr has one line, and it names the argument `from`
  the database is not changed

### EXAMPLE: database_copy_while_rmt_cli_runs (of: database-copy)
GIVEN:
  `source.conf` names a database with the rows of the test database
  another process has the command lock of that database, as
  `rmt-cli mirror` has it while it runs
  `target.conf` names a database that does not exist
WHEN:
  the command `rmt-server database-copy config=target.conf from=source.conf`
  runs
THEN:
  exit_code = 1
  stderr contains
  `Another command of RMT works on the source database. Wait for it to finish.`
  the target database does not exist

### EXAMPLE: database_copy_row_refused (of: database-copy)
GIVEN:
  `source.conf` names a database with the rows of the test database
  `target.conf` names a PostgreSQL database on which database-setup
  ran. A person then added the column `extra` to its table products.
  The column is not null and has no default.
WHEN:
  the command `rmt-server database-copy config=target.conf from=source.conf`
  runs
THEN:
  exit_code = 1
  stderr has a line that starts with
  `The target database refused a row of the table products with the id 100: `
  the target has no row in a table of TYPES
  the source is not changed

### EXAMPLE: uptime_cleanup (of: cleanup-uptime-tracking)
GIVEN:
  the test database, and S1 has a SystemUptime for the day 100 days
  before today and one for yesterday
WHEN:
  the command `rmt-server cleanup-uptime-tracking` runs
THEN:
  exit_code = 0
  S1 has the SystemUptime for yesterday only

### EXAMPLE: uptime_cleanup_without_database (of: cleanup-uptime-tracking)
GIVEN:
  the database is not available
WHEN:
  the command `rmt-server cleanup-uptime-tracking` runs
THEN:
  exit_code = 1

### EXAMPLE: profile_cleanup (of: cleanup-profiles)
GIVEN:
  the test database, with two Profile rows without a SystemProfile row
WHEN:
  the command `rmt-server cleanup-profiles` runs
THEN:
  exit_code = 0
  stdout has the lines `Deleting 2 orphaned profile records...` and
  `Orphaned profile records deleted.`
WHEN:
  the command runs again
THEN:
  stdout has the line `No orphaned profile records detected.`

### EXAMPLE: profile_cleanup_without_database (of: cleanup-profiles)
GIVEN:
  the database is not available
WHEN:
  the command `rmt-server cleanup-profiles` runs
THEN:
  exit_code = 1

### EXAMPLE: log_line_format (of: write-log)
GIVEN:
  Configuration.log_level.rails is `warn`
WHEN:
  the server writes a message `ready` with the level info and a message
  `disk is full` with the level error
THEN:
  standard output has the one line `<3>ERROR: disk is full`

### EXAMPLE: log_without_journal_format (of: write-log)
GIVEN:
  a configuration file `/tmp/rmt.conf` for the test database
  the environment variable `LOG_TO_JOURNALD` is not set
WHEN:
  the command `rmt-server config=/tmp/rmt.conf` runs, and S1 sends
  `GET /connect/systems/activations` without a header `System-Token`
THEN:
  the log has a line that starts with `I, [`, then has a time, ` #`,
  the number of the process and `]`, and ends with
  `  INFO -- : System with login "SCC_s1" authenticated without token header`
  no log line starts with `<`
  no log line has the text `RMT version`

## DEPENDENCIES

The server needs one database at run time, by `database.adapter` of the
Configuration:

| Engine | What the server needs | Oldest version that must work |
|---|---|---|
| MariaDB | a MariaDB server with the database of the Configuration | 11.8 |
| PostgreSQL | a PostgreSQL server with the database of the Configuration | 17 |
| SQLite 3 | no service. The database is a file that the server reads and writes itself. | 3.51 |

The versions are those of SUSE Linux Enterprise Server 15 SP7 and 16.0
with all updates. A host with one of these products and all updates has
at least these versions. An older version of an engine is not part of
the tests.

The package of RMT 3.2.0 recommends the packages `mariadb` and `nginx`.
The package of this server recommends the reverse proxy. It requires no
database server. The administrator selects the database engine.

This specification names no library. The server needs a driver for each
of the three engines, a YAML parser for the configuration file, and JSON
and XML output. The hints for the target language select them. HTTP, JSON
and the random source come from the standard library of the language
where it has them.

rmt-cli is no dependency of the server. Both work with the same database
and the same configuration file. Both have the same record types and the
same Configuration type in their TYPES sections.

## DEPLOYMENT

Runtime: one static binary, `rmt-server`, as a long-running service on
Linux.

Invocation:

```
rmt-server [serve] [config=PATH] [listen=HOST:PORT] [public=PATH]
rmt-server database-setup [config=PATH]
rmt-server database-copy from=PATH [config=PATH]
rmt-server cleanup-uptime-tracking [config=PATH]
rmt-server cleanup-profiles [config=PATH]
```

The first word:

| Word | Effect |
|---|---|
| serve, or no word | The server (see serve) |
| database-setup | Creates the database and its tables, or updates the database of an older RMT, then ends (see database-setup) |
| database-copy | Copies the rows of all tables from another database into the database of the configuration file, then ends (see database-copy) |
| cleanup-uptime-tracking | Deletes old uptime data, then ends |
| cleanup-profiles | Deletes profiles without a system, then ends |

Arguments:

| Argument | Default | Meaning |
|---|---|---|
| config=PATH | /etc/rmt.conf | The configuration file |
| from=PATH | none | The configuration file of the source database, for database-copy only. The argument is required there. |
| listen=HOST:PORT | 127.0.0.1, with the port of `PORT` or 4224 | The address of the server, for serve only |
| public=PATH | /usr/share/rmt/public | The PublicDirectory, for serve only. The argument is for tests. rmt-cli writes the mirror below the default path. |

The server reads three environment variables. RMT 3.2.0 reads the first
two:

| Variable | Effect |
|---|---|
| PORT | The port of the listen address, when the argument `listen` is absent (see serve) |
| LOG_TO_JOURNALD | With a value that is not empty, the log has the journal format (see write-log) |
| RMT_TEST_ROOT | For tests: a directory in front of the default paths of the configuration file and of the PublicDirectory (see load-configuration). A process that starts as root ignores it. |

The configuration file `/etc/rmt.conf` is a YAML file. The package
installs it with the owner `_rmt`, the group `root` and the mode 0640,
and it does not replace a file that the administrator changed. Its
content after installation:

```yaml
database:
  host: localhost
  database: rmt
  username: rmt
  password:
  adapter: mysql2
  encoding: utf8
  timeout: 5000
  pool: 5

scc:
  username:
  password:
  sync_systems: true
  metrics:
    enabled: false
    job_name: rmt

mirroring:
  mirror_drpm: true
  mirror_src: false
  revalidate_repodata: true
  verify_checksums: false
  dedup_method: hardlink

http_client:
  verbose: false
  proxy:
  proxy_auth:
  proxy_user:
  proxy_password:
  low_speed_limit: 512
  low_speed_time: 120

log_level:
  rails: info
  cli: info

web_server:
  min_threads: 5
  max_threads: 5
  workers: 2
```

The section `database` for PostgreSQL:

```yaml
database:
  adapter: postgresql
  host: localhost
  database: rmt
  username: rmt
  password:
  encoding: utf8
  pool: 5
```

The section `database` for SQLite 3:

```yaml
database:
  adapter: sqlite3
  database: /var/lib/rmt/rmt.sqlite3
  timeout: 5000
  pool: 5
```

The keys `port` and `socket` of the section `database` are optional.
The file does not have them after installation. INTERFACES says how
they select the connection. The section `database` for a MariaDB server
on another host, at the port 3307:

```yaml
database:
  adapter: mysql2
  host: db.example.com
  port: 3307
  database: rmt
  username: rmt
  password:
  encoding: utf8
  pool: 5
```

Service units. The names are those of RMT 3.2.0, because administrators,
documentation and rmt-cli use them:

| Unit | Command | Notes |
|---|---|---|
| rmt-server.service | `rmt-server` | The server. It needs rmt-server-migration.service and starts after it. It wants the unit of the reverse proxy. The service manager starts it again when it ends. |
| rmt-server-migration.service | `rmt-server database-setup` | Runs once before every start of the server |
| rmt-server.target | none | Groups rmt-server-migration.service and rmt-server.service |
| rmt-uptime-cleanup.service | `rmt-server cleanup-uptime-tracking` | Started by its timer |
| rmt-uptime-cleanup.timer | none | Once a week, with a random delay of up to 24 hours |

The units of RMT 3.2.0 require the unit `mysql.service`. The units of
this server require no unit of a database server. The administrator
selects the database engine in the configuration file. The units
`rmt-server.service`, `rmt-server-migration.service` and
`rmt-uptime-cleanup.service` have these two directives:

```
Wants=mariadb.service postgresql.service
After=mariadb.service mysql.service postgresql.service
```

As a result, a database server on the same host starts with RMT, and
RMT starts after it. The service manager ignores a unit that the host
does not have. When the database server fails to start, the service
manager still starts the units of RMT, and `database-setup` reports
that it cannot connect. A database server on another host and SQLite 3
need no unit.

`cleanup-profiles` has no unit. An administrator runs it when needed.
The units that run rmt-cli are in the specification of rmt-cli.

`database-copy` has no unit. A person moves RMT to another database in
these steps. The manual page `rmt-cli.8` has the same steps:

1. Stop `rmt-server.service`, the timers of rmt-cli and every other
   program of RMT that uses the database.
2. Copy `/etc/rmt.conf` to a second file, for example
   `/etc/rmt.conf.source`, with the same owner and the same mode.
3. Change the section `database` of `/etc/rmt.conf` so that it names
   the new database. With MariaDB and PostgreSQL, the user of the new
   database must exist on its server.
4. If the old database is from an older RMT, run
   `rmt-server database-setup config=/etc/rmt.conf.source`. This step
   changes the old database.
5. Run `rmt-server database-copy from=/etc/rmt.conf.source`.
6. Start the units again.

The copy does not change the old database and does not delete it. The
second file has the password of the old database. The person removes
both when they are not needed. The mirror directory is not a part of
the copy.

The three service units set the environment variable
`LOG_TO_JOURNALD=1`. In RMT 3.2.0, `rmt-server.service` and
`rmt-server-migration.service` set it.

The services run as the user `_rmt` with the group `nginx`. The package
creates the user as a system user without a login shell, and the group
when it does not exist. The units of RMT 3.2.0 limit the services with
the directives below. The units of this server have the same directives.

```
ProtectSystem=full
ProtectHome=true
PrivateDevices=true
ProtectHostname=true
ProtectClock=true
ProtectKernelTunables=true
ProtectKernelModules=true
ProtectKernelLogs=true
ProtectControlGroups=true
RestrictRealtime=true
PrivateTmp=yes          (rmt-server.service only)
```

Directories:

| Path | Owner | Content |
|---|---|---|
| /usr/share/rmt/public | root | The PublicDirectory. `repo` and `suma` in it are links to the two directories below. `tools` has the client scripts. |
| /var/lib/rmt/public/repo | _rmt, group nginx | The mirror directory. rmt-cli writes it. |
| /var/lib/rmt/public/suma | _rmt, group nginx | The product tree for SUSE Manager. rmt-cli writes it. |
| /var/lib/rmt | _rmt | With SQLite 3, a place for the database file, for example `/var/lib/rmt/rmt.sqlite3`. The units permit the server to write there. The two lock files of INTERFACES are beside the database file. |
| /etc/rmt/ssl | _rmt, group nginx | The certificates of the reverse proxy: `rmt-ca.crt`, `rmt-server.crt`, `rmt-server.key` |

Network:

| Address | Who listens | Use |
|---|---|---|
| 127.0.0.1:4224 | rmt-server | All requests of this specification |
| port 80 and port 443 | the reverse proxy | What clients connect to |
| the host of the database, at `database.port`, or at the port 3306 or 5432 without that setting. For a server on the same host it can be a socket file (see INTERFACES). | the MariaDB or PostgreSQL server | The server connects to it. Not with SQLite 3. |

What the reverse proxy does with a request:

| Path | Port 80 | Port 443 |
|---|---|---|
| a file below the PublicDirectory | the file | the file |
| a directory below /repo, /tools, /suma | a list of its entries | a list of its entries |
| /repo/repoindex.xml | passed to rmt-server | passed to rmt-server |
| /rmt.crt | the file /etc/rmt/ssl/rmt-ca.crt | the same file |
| every other path | passed to rmt-server | passed to rmt-server |

The package takes four files over from RMT 3.2.0 without a change. They
are in the directory `files` of the repository of this specification. A
translation copies them and writes none of them. A file is unchanged
when it has the checksum of the table:

| File in `files` | Path on the host | Mode | SHA-256 checksum |
|---|---|---|---|
| nginx/nginx-http.conf | /etc/nginx/vhosts.d/rmt-server-http.conf | 0644 | fa815008fb4fe93ec39bfe6068db6fddacc5d15238e2b2206e8e754e60b48cab |
| nginx/nginx-https.conf | /etc/nginx/vhosts.d/rmt-server-https.conf | 0644 | a68131dafc711c50a0a1d7f4bb33dcb8ff3480f509107803748512be74f1d025 |
| tools/rmt-client-setup | /usr/share/rmt/public/tools/rmt-client-setup | 0755 | 51c78b8c629f63ce3d993fd0724eafc600314fd788043f32543f421436624912 |
| tools/rmt-client-setup-res | /usr/share/rmt/public/tools/rmt-client-setup-res | 0644 | 526afa7c896c499352b8411b29eaba6e7760843116bf4b914aeaa485dc1f7d7c |

The two nginx files are the configuration of the reverse proxy, and the
table above describes what they do. The package installs them as
configuration files. An update does not replace a file that the
administrator changed. The two files in `tools` are the scripts that a
client downloads from this RMT to register.

On SUSE Linux Enterprise 16 and later, the package does not install
`rmt-server-https.conf`, as in RMT 3.2.0. The reverse proxy does not
start without the certificate files. The Ansible playbook below writes
the HTTPS file together with the certificates.

The Ansible playbook of RMT 3.2.0 is taken over without a change. It is
in the directory `files/ansible`. A package of its own installs it, on
SUSE Linux Enterprise 16 and later only, as in RMT 3.2.0. The package
has the name `ansible-rmt-server`. It requires the package of the
server, Ansible in version 11 or later, and the Python library for
MySQL that the playbook uses. Every file has the mode 0644:

| File in `files/ansible` | Path on the host | SHA-256 checksum |
|---|---|---|
| ansible.cfg | /usr/share/ansible/rmt/ansible.cfg | 4a3ea6d94d82c09c35707c0ff3ca8228938f7c06eac7f4b63dab6a84cfa08799 |
| group_vars/all.yml | /usr/share/ansible/rmt/group_vars/all.yml | e5a1b1c66394d8fb242cbd9f3145e27b8cb5e817c6008b41f41049d91685dbdc |
| group_vars/all.yml.example | /usr/share/ansible/rmt/group_vars/all.yml.example | 66b8cc485064812f2c31d9093fc61e23ea574557bfaac3b0302f12e68b653444 |
| requirements.yml | /usr/share/ansible/rmt/requirements.yml | 10a5a0baac4bf68df760bca0f316e8ba4109d489851972d09e7c757b0eea0249 |
| roles/rmt/defaults/main.yml | /usr/share/ansible/rmt/roles/rmt/defaults/main.yml | a4aac48309093827140bf94b2025fdf161fe856769e3b3f59853fc956f8fbf0b |
| roles/rmt/files/rmt_host_http_ssl.conf | /usr/share/ansible/rmt/roles/rmt/files/rmt_host_http_ssl.conf | 7382a9392361fe2938514a85ae3a2b1af1b99d45bf8c6d7eb26b3aa546d0abf4 |
| roles/rmt/files/rmt_host_plain_text.conf | /usr/share/ansible/rmt/roles/rmt/files/rmt_host_plain_text.conf | fa815008fb4fe93ec39bfe6068db6fddacc5d15238e2b2206e8e754e60b48cab |
| roles/rmt/files/rmt_upstreams.conf | /usr/share/ansible/rmt/roles/rmt/files/rmt_upstreams.conf | e1c681b6d661194e974d907eb648ca3e5caa3e4aeeb9d1a418dceb584feaa752 |
| roles/rmt/handlers/main.yml | /usr/share/ansible/rmt/roles/rmt/handlers/main.yml | 03ba96cfb424c3cfe43a94a3067b3293a2293f4a4c5a361f25630f64e241d818 |
| roles/rmt/meta/main.yml | /usr/share/ansible/rmt/roles/rmt/meta/main.yml | 5e35e323ef7930708ee780a87996aba6a91025051710f0efab58d1752d56b51e |
| roles/rmt/tasks/db_setup.yml | /usr/share/ansible/rmt/roles/rmt/tasks/db_setup.yml | fc40b3cda6d65948db2dcd29c512ae3d1a72dedfeb8876b7c094d57d73c41ddd |
| roles/rmt/tasks/main.yml | /usr/share/ansible/rmt/roles/rmt/tasks/main.yml | f92f0c4b375c18e7f86ac61e1ee7f77df5f65a699d184e1866d908fe4bca5d62 |
| roles/rmt/tasks/ssl_setup.yml | /usr/share/ansible/rmt/roles/rmt/tasks/ssl_setup.yml | 16b8da198638b92c10a7a042f5252e97b2b886132f902ed2b5d6443b4b10dbe0 |
| roles/rmt/templates/rmt.conf.j2 | /usr/share/ansible/rmt/roles/rmt/templates/rmt.conf.j2 | 13f219cddbe00b2ce282fa4db0dfa9e5ea9f13514f6e5773bce6b9bcf2ad7ab9 |
| site.yml | /usr/share/ansible/rmt/site.yml | 673e4422041284f4a49ff9a698a44bca65b096683f39bbfed4599fec1e26f387 |
| tests/test_playbook.yml | /usr/share/ansible/rmt/tests/test_playbook.yml | 2c137addf634661304c3b43be29fb49be45f9a482a96225cb07bb112821e9360 |
| .ansible-lint | not installed, as in RMT 3.2.0 | 4302edb0de5f17d5fc76414af59dd202bca8f82bd0facf0aa72cb73874f11a0b |

The playbook sets up RMT on one host. It installs the packages
`rmt-server`, `mariadb`, `nginx` and `python3-PyMySQL`. It starts
MariaDB, creates the database and its user, and writes `/etc/rmt.conf`.
It creates the certificates and writes three nginx files of its own.
Then it starts `rmt-server-migration.service`, the reverse proxy,
`rmt-server.service` and the four timers. It sets up MariaDB only.

The playbook depends on names that this specification and the
specification of rmt-cli keep: the unit names, the paths and the keys
of `/etc/rmt.conf`. It also installs a package with the name
`rmt-server`. In RMT 3.2.0 that package has the server and rmt-cli. So
the package with this name installs both programs, or it requires the
package of rmt-cli.

Output streams:

| Stream | Content |
|---|---|
| standard output | The log (see write-log), and the lines of database-setup, database-copy and cleanup-profiles |
| standard error | The one line of a start error |

Exit codes:

| Code | Meaning |
|---|---|
| 0 | serve: shutdown after SIGTERM or SIGINT. Other command words: the work is done |
| 1 | The address is in use, the database cannot be reached, or database-setup or database-copy ended with one of its errors |
| 2 | The command line, the variable PORT or the configuration file is wrong |

Declarations for the deployment template backend-service:

| Template key | Declared here |
|---|---|
| CONFIG-METHOD | The configuration file is `/etc/rmt.conf`, in YAML. It is the file of RMT 3.2.0, and rmt-cli reads it too. The argument `config=PATH` names another file. |
| CONFIG-METHOD, key=value-args | `config=PATH`, `listen=HOST:PORT`, `public=PATH`, `from=PATH`, and the five command words of the table above |
| CONFIG-ENV-VARS | Conflict with the template, which forbids them. The server reads PORT and LOG_TO_JOURNALD, as RMT 3.2.0 does. An administrator or a unit that sets them for RMT 3.2.0 gets the same result. The server also reads RMT_TEST_ROOT, for tests only, as rmt-cli does. |
| HTTP-ENDPOINTS | 127.0.0.1:4224, or another port with PORT. The routes are in the table of route-request. An operator who sets `listen` to another address puts a TLS endpoint in front of it. |
| NETWORK-CALLS | The connection to the database server, with MariaDB and PostgreSQL. database-copy also connects to the database server of its source. The server sends no other request. |
| SERVICE-USER | `_rmt`, with the group `nginx`, as RMT 3.2.0 has it |
| FILE-MODIFICATION | None, with one exception: with SQLite 3, the database file and the two lock files beside it |
| SERVICE unit names | `rmt-server.service` and the other units of the table above, in place of the one unit of the template |

This specification does not cover these parts of the package of RMT
3.2.0:

- the registration file for the Service Location Protocol
- the plug-in for supportconfig
