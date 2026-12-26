# rmt-cli

## META
Deployment:   cli-tool
Version:      4.17.0
Spec-Schema:  0.4.0
Author:       SUSE LLC
License:      GPL-2.0-or-later
Verification: none
Safety-Level: QM

This specification describes rmt-cli, the command line tool of the
Repository Mirroring Tool (RMT). RMT is a registration proxy for the SUSE
Customer Center (SCC) and a mirror for package repositories.

An administrator and the timers of the host run rmt-cli. The tool has
four tasks:

- It gets the products, repositories and subscriptions from SCC and
  stores them in the database.
- It mirrors package repositories into the mirror directory.
- It sends the registered systems to SCC.
- It shows and changes what the database has: products, repositories and
  systems.

The database is a MariaDB, a PostgreSQL or an SQLite 3 database. The
server of RMT, rmt-server, works with the same database and gives the
mirrored files to client systems. rmt-server has its own specification,
`rmt-server.spec.md`.

Origin. This specification was derived from the source of RMT 3.2.0
(https://github.com/SUSE/rmt, commit
5a85cb34d5f528058a390375e5344d982caf683f of 2026-12-22). That commit is
on the branch `main`, 251 commits after the tag `v3.2.0` of 2026-09-29.
Its source has the version number 3.2.0, and its package change log has
the entry `Version 3.3 (unreleased)`. In this specification, `RMT 3.2.0`
means that commit. The license and the author are those of that source.
The source names its contributors in its file CONTRIBUTORS.

Scope. This Version covers every command of rmt-cli. It does not cover:

- the program `rmt-data-import`, which reads the data of a Subscription
  Management Tool
- the public cloud plug-ins of RMT 3.2.0, and what `systems remove` does
  for the plug-in for registration sharing
- the script for command completion in the shell

This specification differs from RMT 3.2.0 in these points:

1. More messages have a text in the six other languages of RMT 3.2.0.
   RMT 3.2.0 writes many of its messages in English in every language.
   These are its newer messages and the messages of its command line
   library and of its start. Four more have catalog entries that are
   marked as fuzzy. This Version has a second catalog file for each
   language, `rmt-additions.po`. The file has a text for each of these
   messages and for the messages that are new in this specification.
   It also corrects 20 entries of the catalogs of RMT 3.2.0. No native
   speaker has checked the second files yet (see message-text and
   DEPLOYMENT).
2. No log line has the SCC password or the token of a repository. With
   `http_client.verbose` true, RMT 3.2.0 logs the options of every SCC
   request, and the options have the user name and the password. One
   debug line of RMT 3.2.0 has the URL of a license directory with the
   token.
3. `systems list` and `systems purge` write one table. RMT 3.2.0 writes
   one table per 20 systems, and the column widths of these tables can
   differ.
4. `export repos` writes a warning for a URL of `repos.json` that no
   Repository has. RMT 3.2.0 stops there with an internal error.
5. A failure that RMT 3.2.0 does not handle ends there with a stack
   trace of the Ruby interpreter. rmt-cli writes one line and ends with
   the exit code 1. This specification defines the text of that line
   where it names such a failure.
6. The environment variable `RMT_TEST_ROOT` is new. A test uses it to
   put every file of rmt-cli below a test directory (see start-up). A
   process that starts as the user root ignores the variable.
7. The database can be a MariaDB, a PostgreSQL or an SQLite 3 database,
   and the command lock works with each of them (see INTERFACES). RMT
   3.2.0 supports MariaDB. With another adapter it runs as an
   experiment, without the command lock, and it writes a warning at
   every start.
8. The smaller differences of this table:

| Topic | rmt-cli | RMT 3.2.0 |
|---|---|---|
| Command `tree` | not present | the command line library adds it to every group |
| Unknown command | one line | the library can add a line `Did you mean?` |
| Wrong number of arguments for a `repos custom` command | the message has `rmt-cli repos custom add` | the message has `rmt-cli custom add` |
| Text option without a value, for example `--before` at the end | invocation error | the name of the option is the value |
| `--limit` | whole numbers of 0 or more | also numbers with a fraction |
| `-?` and `-D` | not accepted | other names of `help` |
| Help output | never cut and never wrapped | cut or wrapped at the width of the terminal |
| Line `RMT version` in the journal format | once per run | once for every part that logs |
| `scc.host` is not an HTTP URL | exit code 1 | exit code 0 |
| Number in the debug line about obsolete repositories | the number of removed repositories | always 0 |
| A repository of the SCC repository list that the database does not have | error unknown_scc_repository | internal error |
| An extension that is recommended under one base product in two places | enabled once | handled twice |
| `repos custom add`: an existing id that starts with the new id and a `-` and does not end with a number | ignored | internal error |
| `repos custom detach` for a repository that is not attached | error not_attached | internal error |
| `import data` with missing files | error missing_data_files, one line | the same text inside a stack trace |
| A Debian repository with a wrong signature | this repository fails, the run goes on | internal error, the run ends |
| `--do-not-raise-unpublished` and a repository id that was not found | the id has no product | the id is compared with the row ids of the repositories |
| `systems scc-sync`: SCC rejects the systems with a status other than 413 | error line in the log, the run goes on | internal error |
| `systems list` for a System without a hostname | empty cell | internal error |
| `--before` of `systems purge` | the ten date forms of systems-purge, each with a year of four digits | every form that the date parser of Ruby accepts, for example `28` for a day of the current month |
| The settings `database.port` and `database.socket` | select the connection to the database server (see INTERFACES) | not read |
| `version` with `--debug` | a second line with the checksum of the specification | the version number only |
| Three messages: the last paragraph of the help of `export repos`, `Error while mirroring repository: <message>` and `Could not read '<file>': <error>` | in the language of the run | in English, because RMT 3.2.0 puts the values in before it looks for the catalog entry |
| A catalog entry with a placeholder that its message does not have | not used (see message-text) | internal error when the message is written |
| The text `% {name}`, with a space, in a catalog entry | written as it is. `rmt-additions.po` corrects the three entries that have it. | the value, without a space in front of it |
| A message with a number, without a usable catalog entry | the English text for one thing with the number 1 only | the English text that the plural rule of the selected language gives |
| The flag `fuzzy` of a catalog entry | in a comment line that starts with `#,` | the text `fuzzy` in any comment line of the entry |
| A catalog file with a syntax error | not used, and no message about it | internal error at the start |
| Catalogs of other languages | none | the package has 13 more, and RMT 3.2.0 does not use them |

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

ExitCode := 0 | 1 | 2 | 3
// 0: success. 1: a failure. 2: the database cannot be used. 3: the SCC
// credentials are missing or wrong.

TransferResult := ok | couldnt_resolve_proxy | couldnt_resolve_host | couldnt_connect | operation_timedout | ssl_connect_error | peer_failed_verification | failed
// How a transfer ended on the level below HTTP. ok: an answer arrived.
// failed: every failure that has no name of its own here.

HttpResponse := {
  status:        integer,             // the HTTP status; 0 when no answer arrived
  result:        TransferResult,
  headers:       map of string to string,
  body:          bytes,
  effective_url: string               // the URL after redirects
}

GlobalOptions := {
  debug: boolean                      // -d or --debug; default false
}

FileReference := {
  relative_path: string,              // path of the file below base_url and below base_dir
  base_url:      string,
  base_dir:      string,              // the directory that gets the file
  cache_dir:     string or none,      // a directory that can have an older copy of the file
  checksum_type: string or none,      // for example "sha256"
  checksum:      string or none,      // lower case hexadecimal digits
  size:          integer or none,     // bytes
  arch:          string or none,
  kind:          string or none       // primary, deltainfo, another metadata type, rpm, drpm or deb
}
// One file of a repository. Its URL is base_url with relative_path. Its
// local path is base_dir with relative_path.

MirrorRun := {
  base_dir:         string,           // the mirror directory, or the directory of an export
  mirror_sources:   boolean,
  airgapped:        boolean,          // true for import repos and export repos
  revalidate:       boolean or none,  // none: Configuration.mirroring.revalidate_repodata decides
  verify_checksums: boolean or none   // none: Configuration.mirroring.verify_checksums decides
}

TransferCount := {
  files: integer,                     // files that were downloaded
  bytes: integer                      // the sum of their sizes
}

SccRepository := {
  id:                integer,
  url:               string,
  name:              string,
  description:       string or none,
  enabled:           boolean,
  autorefresh:       boolean,
  installer_updates: boolean
}

SccProduct := {
  id:                      integer,
  identifier:              string,
  version:                 string,
  arch:                    string or none,
  name:                    string,
  friendly_version:        string or none,
  release_type:            string or none,
  release_stage:           string or none,
  product_type:            ProductType or none,
  product_class:           string or none,
  former_identifier:       string or none,
  shortname:               string or none,
  cpe:                     string or none,
  description:             string or none,
  eula_url:                string or none,
  free:                    boolean or none,
  recommended:             boolean or none,
  migration_extra:         boolean or none,
  online_predecessor_ids:  list of integer,
  offline_predecessor_ids: list of integer,
  repositories:            list of SccRepository,
  extensions:              list of SccProduct
}
// One product in the product list of SCC. The list has the base
// products. Each product has its extensions, and these have theirs.

SccSubscription := {
  id:              integer,
  regcode:         string,
  name:            string,
  type:            SubscriptionKind,
  status:          SubscriptionStatus,
  starts_at:       Timestamp or none,
  expires_at:      Timestamp or none,
  system_limit:    integer,
  systems_count:   integer,
  virtual_count:   integer or none,
  product_classes: list of string
}

ProductPayload := {
  id:           integer,
  identifier:   string,
  version:      string,
  arch:         string,
  activated_at: Timestamp,            // created_at of the Activation
  regcode:      string or none        // absent without a Subscription
}

UptimePayload := {
  online_at_day:   string,
  online_at_hours: string
}

ProfilePayload := {
  identifier: string,
  data:       any or none             // the JSON value of Profile.data
}

SystemPayload := {
  login:           string,
  password:        string,
  last_seen_at:    Timestamp or none,
  created_at:      Timestamp,
  system_token:    integer or none,
  hostname:        string or none,
  hwinfo:          any or none,
  products:        list of ProductPayload or none,
  online_at:       list of UptimePayload or none,
  system_profiles: map of string to ProfilePayload or none
}
// One System as rmt-cli sends it to SCC (see systems-scc-sync). A member
// without a value is left out.

SccSystemResult := {
  id:           integer,              // the id of the system at SCC
  login:        string,
  system_token: integer or none
}

ReposFileEntry := {
  url:        string,
  auth_token: string
}
// One entry of the file repos.json.
```

Terms that this specification uses:

- Product string: identifier, version and arch of a Product, joined with
  `/`. Example: `SLES/15.6/x86_64`.
- Friendly name: name, friendly_version, release_type and arch of a
  Product, joined with one space. A value that is none is left out. The
  arch `unknown` is left out.
- Shown version: the friendly_version of a Product, or its version when
  it has no friendly_version.
- Mandatory repository: a Repository with enabled true.
- Custom repository: a Repository with scc_id none. An administrator
  added it. Every other Repository is an SCC repository.
- Mirror directory: `/usr/share/rmt/public/repo`. The package makes it a
  link to `/var/lib/rmt/public/repo`. The directory of a Repository is
  the mirror directory followed by the local_path of the Repository.
- Local path of a URL: the path of the URL. A path that starts with
  `/repo/$RCE/` gets `/$RCE/` in place of that start. An empty path is
  `/`.
- Redirected repository: a Repository whose host is in the list
  `mirroring.redirect_repo_hosts` of the Configuration. The host of its
  external_url is equal to an entry of the list, or it ends with `.` and
  an entry. The comparison ignores the case of letters. Clients get such
  a repository from its external_url, and rmt-cli does not mirror it.
- Human size of a number of bytes: `0 Bytes`, `1 Byte`, and `<n> Bytes`
  below 1024. From 1024 on, the number is divided by 1024 until it is
  below 1024 or the unit EB is reached. The units are KB, MB, GB, TB, PB
  and EB. The result is rounded to three significant digits, and zeros
  at the end of a fraction are left out. Examples: `1 KB`, `1.5 KB`,
  `1.18 MB`, `118 MB`, `1020 KB`.
- Shown time: a Timestamp in the form `YYYY-MM-DD HH:MM:SS UTC`. A
  Timestamp that is none is the empty text.
- ESC: the character with the code 27. With the text that follows it,
  it changes how a terminal shows text: `ESC[1m` bold, `ESC[22m` end of
  bold, `ESC[31m` red, `ESC[32m` green, `ESC[33m` yellow, `ESC[31;1m`
  bold red, `ESC[32;1m` bold green, `ESC[0m` back to normal. rmt-cli
  writes these characters also when its output is not a terminal.
- Four characters of the English messages are not ASCII characters.
  This specification names them: RIGHT-ARROW is U+2192, LEFT-ARROW is
  U+2190, DOWN-ARROW is U+2193, and TIMES is U+00D7. The texts of the
  other languages have more such characters. This specification writes
  those as they are.
- A message is shown between backticks, which are not part of it. `<x>`
  in a message stands for a value. This specification gives every
  message in English. message-text gives its text in the language of
  the run.
- Display width of a text: the number of columns that the text takes on
  a terminal. A character counts as 2 columns when its East Asian Width
  in the Unicode standard is W or F. It counts as 0 when its general
  category is Mn, Me or Cf. Every other character counts as 1. The
  width of a control character and of an emoji is not defined.

## INTERFACES

```
Database {
  // The database that Configuration.database names. Its engine is
  // MariaDB, PostgreSQL or SQLite 3. It has the tables of TYPES, with
  // their unique keys. rmt-server creates them.
  required-methods:
    Read(table, condition) -> rows | DatabaseFailure
    Write(table, change) -> none | UniqueViolation | DatabaseFailure
    InTransaction(steps) -> result | DatabaseFailure
        Every change of the steps takes effect, or none does.
    AcquireLock(name, seconds) -> acquired | busy | DatabaseFailure
        The command lock. It belongs to the process. It waits up to the
        given number of seconds while another process has the lock of
        this name.
    ReleaseLock(name) -> none | DatabaseFailure

  implementations-required:
    production:  one of three engines, by Configuration.database.adapter:
                 a MariaDB server, a PostgreSQL server, or an SQLite 3
                 database file
    test-double: a database of each of the three engines, with the same
                 tables, that a test creates empty and removes afterwards
}
```

rmt-cli opens the database when a command first needs it. It tells four
kinds of DatabaseFailure apart:

| Kind | With MariaDB and PostgreSQL | With SQLite 3 |
|---|---|---|
| AccessDenied | the server rejects the user name or the password | does not occur |
| CannotConnect | there is no connection to the server | does not occur |
| NoDatabase | the server has no database of that name | the database file does not exist. rmt-cli does not create it. |
| CannotOpen | does not occur | the database file exists, and the user of the process cannot read it or cannot write it |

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
rmt-cli makes sure that these rules apply with each engine:

1. Text comparison. Every comparison of text in the database ignores
   the case of the letters A to Z. This applies to a lookup by a text
   value, to a unique key, to a test for "contains" or "starts with",
   and to an ordering. Examples are the lookups by friendly_id, by
   login, by product identifier and by external_url. MariaDB does this
   with the collations of the tables of RMT 3.2.0. How other letters
   compare, and how spaces at the end of a text compare, is not
   defined.
   rmt-server compares two values exactly, the password and the system
   token of a System. rmt-cli does not compare these two values.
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
8. The command lock. AcquireLock gives the lock to one process at a
   time, among all processes that use the same database. The lock ends
   when the process ends, also after a crash.
   a. MariaDB: the named lock of the database server, as in RMT 3.2.0.
      An rmt-cli of RMT 3.2.0 on the same server waits for the same
      lock.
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

A person moves the data of a database to another engine with the
command `rmt-server database-copy` (see the specification of
rmt-server).

```
HttpClient {
  // Requests to SCC and to the hosts of the repositories.
  required-methods:
    Send(method, url, headers, body, credentials) -> HttpResponse
        Sends the header `User-Agent: RMT/<Version>`. Uses the proxy of
        Configuration.http_client when it has one: the address proxy,
        the method proxy_auth (default: the client and the proxy agree
        on one), and proxy_user with proxy_password when both have a
        value. Ends a transfer that is slower than low_speed_limit bytes
        per second for low_speed_time seconds, with operation_timedout.
        Accepts compressed answers and returns the body uncompressed.
        Follows redirects when the caller asks for it.
  implementations-required:
    production:  HTTP and HTTPS, with the certificate authorities of the
                 host
    test-double: a server that a test starts on the loopback address
}

FileSystem {
  // The mirror directory, the directories of import and export, the
  // directory for temporary files of the host, and the files of
  // start-up.
  required-methods:
    Read(path) -> content | NotFound | Failure
    Write(path, content) -> none | Failure
    Stat(path) -> size, modification time, inode, link count | NotFound
    SetTimes(path, time) -> none | Failure
    Move(from, to) -> none | Failure
    Copy(from, to, keep times) -> none | Failure
    Link(from, to) -> none | Failure
        A hard link.
    Remove(path) -> none | Failure
        A file, or a directory with its content.
    MakeDirectory(path) -> none | Failure
        With the directories above it.
    Find(directory, pattern) -> paths
        Every file below the directory whose name fits the pattern. A
        directory whose name starts with `.` is not searched.
  implementations-required:
    production:  the file system of the host
    test-double: a temporary directory (see RMT_TEST_ROOT in start-up)
}

SignatureTool {
  // The program `gpg` of the host.
  required-methods:
    ImportKey(home, keyring, key file) -> exit code, output
        gpg --homedir <home> --no-default-keyring --keyring <keyring>
            --import <key file>
    Verify(home, keyring, signature file, signed file) -> exit code, output
        gpg --homedir <home> --no-default-keyring --keyring <keyring>
            --verify <signature file> <signed file>
  implementations-required:
    production:  the program gpg, version 2
    test-double: the same program, with keys that a test creates
}

Clock {
  required-methods:
    Now() -> Timestamp
    Wait(seconds) -> none
  implementations-required:
    production:  the clock of the host
    test-double: a clock that a test sets, with waits that end at once
}

RandomSource {
  required-methods:
    NewUuid() -> string
        A random UUID of version 4 in the form
        xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx.
  implementations-required:
    production:  the random source of the operating system
    test-double: a source that returns the values that a test gives
}

Console {
  // The three standard streams.
  required-methods:
    ReadLine() -> text | end of input
        One line from standard input, without its line break.
    WriteOut(text) -> none
    WriteErr(text) -> none
  implementations-required:
    production:  the standard streams of the process
    test-double: streams that a test fills and reads
}
```

The tool can be used without rmt-server. The two share the data model
and the Configuration, which are the same in both specifications.

Every run of rmt-cli has the same frame. start-up prepares the process.
parse-command-line finds the command. The command runs. When the command
ends with an error, report-failure writes the message and gives the exit
code. A command that ends without an error has the exit code 0.

## BEHAVIOR: sync
Constraint: required

`rmt-cli sync`. Gets the products, repositories and subscriptions of the
organization from SCC and stores them.

INPUTS:
```
options: GlobalOptions
```

OUTPUTS:
```
log lines on standard output
ExitCode
```

PRECONDITIONS:
- start-up ended without an error

STEPS:
1. Run run-locked with a wait of 1 second around the steps 2 to 9; on
   failure → locked.
2. If `scc.username` or `scc.password` of the Configuration has no value
   → scc_credentials.
3. Log `Downloading data from SCC`, level info.
4. Log `Loading product data from SCC`, level info. Get the list of
   SccProduct from `/organizations/products` with scc-request; on
   failure → the error of scc-request.
5. Run the product steps of store-scc-data with the list; on failure →
   the error of store-scc-data.
6. Log `Loading repository data from SCC`, level info. Get the list of
   SccRepository from `/organizations/repositories` with scc-request.
7. Run the repository steps of store-scc-data with the list.
8. Log `Removing obsolete repositories`, level info. If the list of
   step 6 is not empty, delete every SCC repository whose scc_id is not
   in the list. When at least one was deleted, log
   `Successfully removed <n> obsolete repositories`, level debug.
9. Log `Loading subscription data from SCC`, level info. Get the list of
   SccSubscription from `/organizations/subscriptions` with scc-request.
   Run the subscription steps of store-scc-data with the list.

POSTCONDITIONS:
- the tables products, products_extensions, product_predecessors,
  services, repositories, repositories_services, subscriptions and
  subscription_product_classes have the data of SCC
- `mirroring_enabled` and `last_mirrored_at` of a Repository that was
  there before are not changed
- custom repositories are not changed, except one that has the
  external_url of an SCC repository (see store-scc-data)

ERRORS:
- locked: see run-locked. Exit code 1.
- scc_credentials: see report-failure. Exit code 3.
- every error of scc-request and of store-scc-data

## BEHAVIOR: products-list
Constraint: required

`rmt-cli products list`, also `rmt-cli products ls`. Shows products.

INPUTS:
```
all:           boolean          // --all, -a
release_stage: string or none   // --release-stage, -r
csv:           boolean          // --csv
name:          string           // --name; default empty
version:       string           // --version; default empty
arch:          string           // --arch; default empty
```

OUTPUTS:
```
a table or CSV on standard output
ExitCode 0
```

PRECONDITIONS:
- start-up ended without an error

STEPS:
1. With `all`: take every Product. Without it: take every Product that
   has a mandatory repository and whose mandatory repositories all have
   mirroring_enabled true.
2. Keep the products that fit every filter that has a value:
   a. release_stage: the release_stage is equal to the value.
   b. name: the name contains the value, or the identifier is equal to
      the value. In the comparison with the name, two characters of the
      value are wildcards, as in RMT 3.2.0: `%` stands for any text,
      also for no text, and `_` stands for any one character. A `\`
      before a character takes its special meaning away.
   c. version: the version is equal to the value. Before the comparison,
      every `SP` in the value, with the spaces around it and in any case
      of letters, becomes `.`. Example: `12 SP4` becomes `12.4`.
   d. arch: the arch is equal to the value.
3. Order the products by name, then version, then arch.
4. If no product is left:
   a. With `all` and with empty name, version and arch: write
      `Run 'rmt-cli sync' to synchronize with your SUSE Customer Center data first.`
      to standard error.
   b. In every other case: write
      `No matching products found in the database.` to standard error.
5. If products are left and `csv` is set, write them with render-csv.
   The columns are `ID`, `Product`, `Version`, `Arch`, `Product String`,
   `Release Stage`, `Mirror?` and `Last mirrored`. The first six values
   are the id, the shortname, the shown version, the arch, the product
   string and the release_stage. The last two are the mirror state as
   `true` or `false`, and the last mirror time.
6. If products are left and `csv` is not set, write them with
   render-table. The columns are `ID`, `Product`, `Version`, `Arch`,
   `Mirror?` and `Last mirrored`. The cell `Product` has two lines: the
   name and the product string. `Mirror?` is `Mirror` or
   `Don't Mirror`.
7. Without `all` and without `csv`, write
   `Only enabled products are shown by default. Use the '--all' option to see all products.`
   to standard output.

The mirror state of a Product is true in two cases. It has mandatory
repositories, and all of them have mirroring_enabled true. Or it has no
mandatory repository, it has other repositories, and all of them have
mirroring_enabled true. The last mirror time of a Product is the latest
last_mirrored_at of its repositories with mirroring_enabled true, as a
shown time.

POSTCONDITIONS:
- the database is not changed

ERRORS:
- none. An empty result is not an error.

## BEHAVIOR: products-change
Constraint: required

`rmt-cli products enable TARGETS` and `rmt-cli products disable TARGETS`.
Marks the repositories of products for mirroring, or removes the mark.

INPUTS:
```
enable:      boolean            // true for enable, false for disable
targets:     list of string
all_modules: boolean            // --all-modules, for enable only
```

OUTPUTS:
```
lines on standard output
ExitCode
```

PRECONDITIONS:
- start-up ended without an error

STEPS:
1. Split every target at commas and at white space, and drop empty
   parts. If no target is left → no_targets.
2. For each target, in the given order, run find-products.
   a. On failure, write the message of find-products to standard output,
      remember the target as failed, and go on with the next target.
   b. Write `Found product by target <target>: <names>.` to standard
      output. `<names>` are the friendly names, joined with `, `. For
      more than one product the line starts with `Found products`.
   c. Do the steps 3 to 5 for each found product.
3. For enable, write `Enabling <friendly name>:`. For disable, write
   `Disabling <friendly name>:`.
4. The products to change are the found product and, for enable, these
   extensions in the order of their ids:
   a. Without `all_modules`: every Product that a ProductExtension row
      with recommended true gives as extension for the found product as
      root product.
   b. With `all_modules`: the products of a, and every Product with
      free true that a ProductExtension row gives as extension for the
      found product as root product.
5. For each product to change:
   a. Write its friendly name and `:`, after two spaces.
   b. For enable, take its repositories with mirroring_enabled false
      that are mandatory or have installer_updates true. For disable,
      take its repositories with mirroring_enabled true.
   c. Set mirroring_enabled of these repositories to the value of
      `enable`.
   d. Without such a repository, write
      `All repositories have already been enabled.` or
      `All repositories have already been disabled.`, after four spaces.
   e. For each changed repository, in the order of the names, write
      `Enabled repository <name>.` or `Disabled repository <name>.`,
      after four spaces.
6. If a target failed → not_found.
7. For disable, write an empty line and then
   `ESC[1mTo clean up downloaded files, run 'rmt-cli repos clean'ESC[22m`.

POSTCONDITIONS:
- last_mirrored_at and the mirrored files are not changed
- the targets before and after a failed target are handled

ERRORS:
- no_targets: `No product IDs supplied`. Exit code 1.
- not_found: for enable `Product <target> could not be found and was not enabled.`,
  for disable with `disabled`. For more than one failed target:
  `Products <targets> could not be found and were not enabled.`, with
  the targets joined with `, `. Exit code 1.

## BEHAVIOR: products-show
Constraint: required

`rmt-cli products show TARGET`. Shows one product and its repositories.

INPUTS:
```
target: string
```

OUTPUTS:
```
lines on standard output
ExitCode 0
```

PRECONDITIONS:
- start-up ended without an error

STEPS:
1. Run find-products with the target. On failure, write the message of
   find-products to standard output and end with the exit code 0.
2. Take the found product with the lowest id.
3. Write `Product: <friendly name> (ID: <id>)`.
4. Write `Description: <description>`.
5. Write `Repositories:`. For a product without a repository write
   `Repositories are not available for this product.` in its place.
6. For each repository, in the order of the ids, write
   `* <name> (id: <friendly_id>) (<mandatory>, <enabled>, <mirrored>)`.
   `<mandatory>` is `mandatory` or `non-mandatory`. `<enabled>` is
   `enabled` or `not enabled`, by mirroring_enabled. `<mirrored>` is
   `mirrored at <shown time>` of last_mirrored_at, or `not mirrored`.

POSTCONDITIONS:
- the database is not changed

ERRORS:
- none. A target without a product is not an error of this command.

## BEHAVIOR: repos-list
Constraint: required

`rmt-cli repos list`, also `rmt-cli repos ls`. Shows the SCC
repositories.

INPUTS:
```
all: boolean                    // --all, -a
csv: boolean                    // --csv
```

OUTPUTS:
```
a table or CSV on standard output
ExitCode 0
```

PRECONDITIONS:
- start-up ended without an error

STEPS:
1. Take the SCC repositories. Without `all`, keep those with
   mirroring_enabled true. Order them by name, then description.
2. If none is left: with `all`, write
   `Run 'rmt-cli sync' to synchronize with your SUSE Customer Center data first.`
   to standard error. Without `all`, write `No repositories enabled.` to
   standard error.
3. If repositories are left and `csv` is set, write them with
   render-csv. The columns are `ID`, `Product`, `Description`,
   `Mandatory?`, `Mirror?` and `Last mirrored`. The values are the
   friendly_id, the name, the description, enabled and mirroring_enabled
   as `true` or `false`, and last_mirrored_at as a shown time.
4. If repositories are left and `csv` is not set, write them with
   render-table. The columns are `ID`, `Product`, `Mandatory?`,
   `Mirror?` and `Last mirrored`. The values are the friendly_id, the
   description, `Mandatory` or `Not Mandatory`, `Mirror` or
   `Don't Mirror`, and last_mirrored_at as a shown time.
5. Without `all` and without `csv`, write
   `Only enabled repositories are shown by default. Use the '--all' option to see all repositories.`
   to standard output.

POSTCONDITIONS:
- the database is not changed

ERRORS:
- none

## BEHAVIOR: repos-change
Constraint: required

`rmt-cli repos enable IDS`, `rmt-cli repos disable IDS`,
`rmt-cli repos custom enable IDS` and `rmt-cli repos custom disable IDS`.
Marks repositories for mirroring, or removes the mark.

INPUTS:
```
enable: boolean
custom: boolean                 // true for the two commands of `repos custom`
ids:    list of string
```

OUTPUTS:
```
lines on standard output
ExitCode
```

PRECONDITIONS:
- start-up ended without an error

STEPS:
1. Split every id at commas and at white space, and drop empty parts.
   If no id is left → no_ids.
2. For each id, in the given order, run find-repository with the id and
   `custom`.
   a. On failure, write `Repository by ID <id> not found.` to standard
      error, remember the id as failed, and go on.
   b. Set mirroring_enabled of the Repository to the value of `enable`.
   c. Write `Repository by ID <id> successfully enabled.` or
      `Repository by ID <id> successfully disabled.` to standard output.
3. If an id failed → not_found.
4. For disable, write an empty line and then
   `ESC[1mTo clean up downloaded files, please run 'rmt-cli repos clean'ESC[22m`.

POSTCONDITIONS:
- last_mirrored_at and the mirrored files are not changed

ERRORS:
- no_ids: `No repository IDs supplied`. Exit code 1.
- not_found: `Repository by ID <id> could not be found and was not enabled.`,
  for disable with `disabled`. For more than one failed id:
  `Repositories by IDs <ids> could not be found and were not enabled.`,
  with the ids joined with `, `. Exit code 1.

## BEHAVIOR: repos-clean
Constraint: required

`rmt-cli repos clean`. Removes the mirrored files of repositories that
are not marked for mirroring.

INPUTS:
```
confirmation: boolean           // --confirmation, --no-confirmation; default true
```

OUTPUTS:
```
text on standard output
ExitCode 0
```

PRECONDITIONS:
- start-up ended without an error

STEPS:
1. Take every Repository with mirroring_enabled false whose directory
   exists.
2. If there is none, write
   `RMT only found locally mirrored files of repositories that are marked to be mirrored.`
   and end.
3. Write the block below. `<descriptions>` is one line per Repository
   with its description.

```
RMT found locally mirrored files from the following repositories which are not marked to be mirrored:

ESC[31m<descriptions>

ESC[0mESC[1mWould you like to continue and remove the locally mirrored files of these repositories?
ESC[22m  Only 'yes' will be accepted.

  ESC[1mEnter a value:ESC[22m
```

   The last line has two spaces after `ESC[22m` and no line break.
4. With `confirmation`, read one line from standard input. Drop the
   white space at its ends. If it is not `yes`, write an empty line and
   `Clean cancelled.`, and end. The answer is `yes` in every language,
   and the block of step 3 shows `yes` in every language.
5. Write a line break.
6. For each Repository of step 1:
   a. Write
      `Deleting locally mirrored files from repository '<description>'...`.
   b. Take every DownloadedFile whose local_path starts with the
      directory of the Repository. Add their file_size values to the
      total.
   c. Remove the directory with its content; on failure →
      remove_failed.
   d. Delete these DownloadedFile rows.
7. Write a line break, then
   `ESC[32mClean finished. An estimated <human size> was removed.ESC[0m`
   with the total, and a line break.

POSTCONDITIONS:
- the Repository rows are not changed
- files of repositories with mirroring_enabled true are not removed

ERRORS:
- remove_failed: the text of the failure. Exit code 1.

## BEHAVIOR: repos-custom-add
Constraint: required

`rmt-cli repos custom add URL NAME`. Creates a custom repository.

INPUTS:
```
url:  string
name: string
id:   string or none            // --id
```

OUTPUTS:
```
one line on standard output
ExitCode
```

PRECONDITIONS:
- start-up ended without an error

STEPS:
1. Split the url at its first `?`. The part after it is the token. A
   url without `?` has no token.
2. If the url has no token and does not end with `/`, add `/`.
3. The friendly id is `id` when it is given. Without it, it is made
   from the name:
   a. Drop the white space at the ends. Replace every run of white
      space with `-`. Remove every character that is not a letter, a
      digit, `-` or `_`. Change capital letters to small letters.
   b. If the result has digits only, or no Repository has it as
      friendly_id, it is the friendly id.
   c. In every other case, look at the repositories whose friendly_id
      is the result, a `-` and a whole number. The friendly id is the
      result, a `-`, and the highest of these numbers plus 1. Without
      such a Repository the number is 1.
4. If a Repository has the url as external_url → url_exists.
5. If `id` is given and a Repository has it as friendly_id → id_exists.
6. If the friendly id has digits only → numeric_id.
7. Create a Repository with these values:
   a. name: the name without the white space at its ends
   b. friendly_id: the friendly id
   c. external_url: the url, and auth_token: the token
   d. local_path: the local path of the url
   e. scc_id none, enabled false, autorefresh true and
      mirroring_enabled true
8. Write `Successfully added custom repository.` to standard output.

For the errors of the steps 4 to 6, rmt-cli writes the text of the error
to standard error first, between `ESC[31m` and `ESC[0m`. Then it ends
with the message `Couldn't add custom repository.`.

POSTCONDITIONS:
- the new Repository belongs to no product. `repos custom attach` gives
  it to a product.

ERRORS:
- url_exists: `A repository by the URL <url> already exists (ID <friendly_id>).`
  Exit code 1.
- id_exists: `A repository by the ID <id> already exists.` Exit code 1.
- numeric_id: `Please provide a non-numeric ID for your custom repository.`
  Exit code 1.

## BEHAVIOR: repos-custom-list
Constraint: required

`rmt-cli repos custom list`, also `rmt-cli repos custom ls`.

INPUTS:
```
csv: boolean                    // --csv
```

OUTPUTS:
```
a table or CSV on standard output
ExitCode
```

PRECONDITIONS:
- start-up ended without an error

STEPS:
1. Take the custom repositories, ordered by name. If there is none →
   none_found.
2. The columns are `ID`, `Name`, `URL`, `Mandatory?`, `Mirror?` and
   `Last Mirrored`. The values are the friendly_id, the name, the
   external_url, enabled, mirroring_enabled, and last_mirrored_at as a
   shown time.
3. With `csv`, write them with render-csv, with enabled and
   mirroring_enabled as `true` or `false`.
4. Without `csv`, write them with render-table, with `Mandatory` or
   `Not Mandatory`, and `Mirror` or `Don't Mirror`.

POSTCONDITIONS:
- the database is not changed

ERRORS:
- none_found: `No custom repositories found.` Exit code 1.

## BEHAVIOR: repos-custom-remove
Constraint: required

`rmt-cli repos custom remove ID`, also `rmt-cli repos custom rm ID`.

INPUTS:
```
id: string
```

OUTPUTS:
```
one line on standard output
ExitCode
```

PRECONDITIONS:
- start-up ended without an error

STEPS:
1. Run find-repository with the id and custom true; on failure →
   not_found.
2. Delete the Repository.
3. Write `Removed custom repository by ID <id>.` to standard output.

POSTCONDITIONS:
- no product has the repository any more
- the mirrored files of the repository stay. `repos clean` does not
  find them, because the Repository row is gone.

ERRORS:
- not_found: `Repository by ID <id> not found.` Exit code 1.

## BEHAVIOR: repos-custom-products
Constraint: required

`rmt-cli repos custom products ID`. Shows the products that have a
custom repository.

INPUTS:
```
id:  string
csv: boolean                    // --csv
```

OUTPUTS:
```
a table or CSV on standard output
ExitCode
```

PRECONDITIONS:
- start-up ended without an error

STEPS:
1. Run find-repository with the id and custom true; on failure →
   not_found.
2. Take the products whose Service has the Repository, each once, in
   the order of their ids. If there is none → no_products.
3. The values of a row are the id, the name, the shown version and the
   arch.
4. With `csv`, write them with render-csv and the columns `ID`, `Name`,
   `Version` and `Architecture`.
5. Without `csv`, write them with render-table and the columns
   `Product ID`, `Product Name`, `Product Version` and
   `Product Architecture`.

POSTCONDITIONS:
- the database is not changed

ERRORS:
- not_found: `Repository by ID <id> not found.` Exit code 1.
- no_products: `No products attached to repository.` Exit code 1.

## BEHAVIOR: repos-custom-attach
Constraint: required

`rmt-cli repos custom attach ID PRODUCT_ID` and
`rmt-cli repos custom detach ID PRODUCT_ID`. Gives a custom repository
to a product, or takes it away.

INPUTS:
```
attach:     boolean             // false for detach
id:         string
product_id: string
```

OUTPUTS:
```
one line on standard output
ExitCode
```

PRECONDITIONS:
- start-up ended without an error

STEPS:
1. Run find-repository with the id and custom true; on failure →
   not_found.
2. Find the Product with the id `product_id`; if there is none →
   no_product.
3. For attach: create the RepositoryService row for the Repository and
   the Service of the Product, unless it exists. Write
   `Attached repository to product '<name>'.` with the name of the
   Product.
4. For detach: if that row does not exist → not_attached. Delete it.
   Write `Detached repository from product '<name>'.`

POSTCONDITIONS:
- after attach, rmt-server lists the repository in the service of the
  product

ERRORS:
- not_found: `Repository by ID <id> not found.` Exit code 1.
- no_product: `Cannot find product by ID <product_id>.` Exit code 1.
- not_attached: `Repository by ID <id> is not attached to product '<name>'.`
  Exit code 1.

## BEHAVIOR: mirror-all
Constraint: required

`rmt-cli mirror all`, also `rmt-cli mirror`. Mirrors every repository
that is marked for mirroring.

INPUTS:
```
do_not_raise_unpublished: boolean          // --do-not-raise-unpublished
revalidate:               boolean or none  // --revalidate, --no-revalidate
verify_checksums:         boolean or none  // --verify-checksums, --no-verify-checksums
```

OUTPUTS:
```
log lines on standard output
ExitCode
```

PRECONDITIONS:
- start-up ended without an error

STEPS:
1. Check the options with step 1 of mirror-repositories; on failure →
   option_conflict.
2. Run run-locked with a wait of 1800 seconds around the steps 3 to 6;
   on failure → locked.
3. Run mirror-product-tree into the mirror directory. On failure, add
   `Mirroring SUMA product tree failed: <message>` to the mirror errors.
4. If no Repository has mirroring_enabled true → nothing_to_mirror.
5. Take the repositories with mirroring_enabled true that this run did
   not handle yet. Run mirror-repositories with them. Do this step
   again until no such Repository is left.
6. Run finish-mirroring with the number of handled repositories; on
   failure → mirror_errors.

A Repository that is marked for mirroring during the run is mirrored in
the same run.

POSTCONDITIONS:
- every Repository that was mirrored without an error has a new
  last_mirrored_at
- a Repository whose mirroring failed keeps its old files and its old
  last_mirrored_at

ERRORS:
- option_conflict: see mirror-repositories. Exit code 1.
- locked: see run-locked. Exit code 1.
- nothing_to_mirror: `There are no repositories marked for mirroring.`
  Exit code 1.
- mirror_errors: see finish-mirroring. Exit code 1.

## BEHAVIOR: mirror-repository
Constraint: required

`rmt-cli mirror repository IDS`. Mirrors the repositories with the given
friendly ids.

INPUTS:
```
ids:                      list of string
do_not_raise_unpublished: boolean
revalidate:               boolean or none
verify_checksums:         boolean or none
```

OUTPUTS:
```
log lines on standard output
ExitCode
```

PRECONDITIONS:
- start-up ended without an error

STEPS:
1. Check the options with step 1 of mirror-repositories; on failure →
   option_conflict.
2. Run run-locked with a wait of 1800 seconds around the steps 3 to 6;
   on failure → locked.
3. Split every id at commas and at white space, and drop empty parts.
   If no id is left → no_ids.
4. For each id, find the Repository with that friendly_id. Without one,
   add `Repository with ID <id> not found` to the mirror errors.
5. Run mirror-repositories with the found repositories, in the order of
   the ids.
6. Run finish-mirroring with the number of ids; on failure →
   mirror_errors.

POSTCONDITIONS:
- as for mirror-all

ERRORS:
- option_conflict: see mirror-repositories. Exit code 1.
- locked: see run-locked. Exit code 1.
- no_ids: `No repository IDs supplied`. Exit code 1.
- mirror_errors: see finish-mirroring. Exit code 1.

## BEHAVIOR: mirror-product
Constraint: required

`rmt-cli mirror product IDS`. Mirrors the repositories of the given
products that are marked for mirroring.

INPUTS:
```
targets:                  list of string
do_not_raise_unpublished: boolean
revalidate:               boolean or none
verify_checksums:         boolean or none
```

OUTPUTS:
```
log lines on standard output
ExitCode
```

PRECONDITIONS:
- start-up ended without an error

STEPS:
1. Check the options with step 1 of mirror-repositories; on failure →
   option_conflict.
2. Run run-locked with a wait of 1800 seconds around the steps 3 to 6;
   on failure → locked.
3. Split every target at commas and at white space, and drop empty
   parts. If no target is left → no_targets.
4. For each target, run find-products.
   a. A target that is a number without a Product: add
      `Product with ID <target> not found` to the mirror errors. With
      `do_not_raise_unpublished`, remember the target as a failed
      product.
   b. Another target without a Product: add
      `Product for target <target> not found` to the mirror errors.
   c. For each found Product, take its repositories with
      mirroring_enabled true. Without one, add
      `Product <target> has no repositories enabled` to the mirror
      errors. With `do_not_raise_unpublished`, remember the target as a
      failed product.
5. Run mirror-repositories with the repositories of step 4, in that
   order. A Repository that two products have is mirrored twice.
6. Run finish-mirroring with the number of these repositories; on
   failure → mirror_errors.

POSTCONDITIONS:
- as for mirror-all

ERRORS:
- option_conflict: see mirror-repositories. Exit code 1.
- locked: see run-locked. Exit code 1.
- no_targets: `No product IDs supplied`. Exit code 1.
- mirror_errors: see finish-mirroring. Exit code 1.

## BEHAVIOR: import-data
Constraint: required

`rmt-cli import data PATH`. Reads the data of SCC from files that
`export data` wrote on another host.

INPUTS:
```
path: string
```

OUTPUTS:
```
log lines on standard output
ExitCode
```

PRECONDITIONS:
- start-up ended without an error

STEPS:
1. Run run-locked with a wait of 1 second around the next steps; on
   failure → locked.
2. Make the path absolute. If it is not a directory → not_a_directory.
3. If one of the files `organizations_products.json`,
   `organizations_repositories.json` and
   `organizations_subscriptions.json` is not in the directory →
   missing_data_files, with the names of the missing files.
4. Log `Importing SCC data from <path>`, level info.
5. Read the three files as JSON lists of SccProduct, SccRepository and
   SccSubscription; if a file is not such a list → bad_data_file.
6. Run the product steps, the repository steps and the subscription
   steps of store-scc-data, in this order; on failure → the error of
   store-scc-data.

POSTCONDITIONS:
- as for sync, with one difference: no Repository is deleted
- rmt-cli sends no request

ERRORS:
- locked: see run-locked. Exit code 1.
- not_a_directory: `<path> is not a directory.` Exit code 1.
- missing_data_files: `Missing data files: <names>`, with the names
  joined with `, `. Exit code 1.
- bad_data_file: `<file> is not a JSON list.` Exit code 1.
- every error of store-scc-data

## BEHAVIOR: import-repos
Constraint: required

`rmt-cli import repos PATH`. Mirrors repositories from a directory that
`export repos` filled on another host.

INPUTS:
```
path: string
```

OUTPUTS:
```
log lines on standard output, warnings on standard error
ExitCode
```

PRECONDITIONS:
- start-up ended without an error

STEPS:
1. Run run-locked with a wait of 1 second around the next steps; on
   failure → locked.
2. Make the path absolute. If it is not a directory → not_a_directory.
3. If the directory has no file `repos.json` → no_repos_file.
4. Run mirror-product-tree with the source `file://<path>/suma/` into
   the mirror directory. On failure, log
   `Failed to import the suma product tree: <message>`, level warn.
5. Read `repos.json` as a list of ReposFileEntry.
6. For each entry, find the Repository with the external_url of the
   entry.
   a. Without one, write
      `repository by URL <url> does not exist in database` to standard
      error and go on.
   b. Run mirror-one-repository for the Repository with the source
      `file://<path>` followed by the local path of the url. The
      MirrorRun has the mirror directory as base_dir, airgapped true,
      and mirror_sources from `mirroring.mirror_src`.
   c. On success, set last_mirrored_at of the Repository to Now(). The
      external_url of the Repository is not changed.
   d. On failure, log the message, level warn, and go on.

POSTCONDITIONS:
- a failed Repository does not change the exit code
- rmt-cli sends no request

ERRORS:
- locked: see run-locked. Exit code 1.
- not_a_directory: `<path> is not a directory.` Exit code 1.
- no_repos_file: `<path>/repos.json does not exist.` Exit code 1.

## BEHAVIOR: export-data
Constraint: required

`rmt-cli export data PATH`. Writes the data of SCC into files, for a
host that cannot reach SCC.

INPUTS:
```
path: string
```

OUTPUTS:
```
five files in the directory, log lines on standard output
ExitCode
```

PRECONDITIONS:
- start-up ended without an error

STEPS:
1. Make the path absolute. If it is not a directory → not_a_directory.
   If the user of the process cannot write to it → not_writable.
2. If `scc.username` or `scc.password` has no value → scc_credentials.
3. Log `Exporting data from SCC to <path>`, level info.
4. Log `Exporting products`, level info. For each of the two product
   lists, log `Loading product data from SCC`, get the list with
   scc-request, and write it as JSON:
   `/organizations/products` to `organizations_products.json`, and
   `/organizations/products/unscoped` to
   `organizations_products_unscoped.json`.
5. Log `Exporting repositories`, then
   `Loading repository data from SCC`. Write the list of
   `/organizations/repositories` to `organizations_repositories.json`.
6. Log `Exporting subscriptions`, then
   `Loading subscription data from SCC`. Write the list of
   `/organizations/subscriptions` to `organizations_subscriptions.json`.
7. Log `Exporting orders`. Write the list of `/organizations/orders` to
   `organizations_orders.json`.

All log lines of the steps 4 to 7 have the level info. On a failure of
scc-request → the error of scc-request.

POSTCONDITIONS:
- the database is not changed
- each file has one JSON list with every member that SCC sent

ERRORS:
- not_a_directory: `<path> is not a directory.` Exit code 1.
- not_writable: `<path> is not writable by user <user>.` Exit code 1.
- scc_credentials: see report-failure. Exit code 3.
- every error of scc-request

## BEHAVIOR: export-settings
Constraint: required

`rmt-cli export settings PATH`. Writes the list of the repositories that
are marked for mirroring.

INPUTS:
```
path: string
```

OUTPUTS:
```
the file repos.json in the directory, one line on standard output
ExitCode
```

PRECONDITIONS:
- start-up ended without an error

STEPS:
1. Make the path absolute. If it is not a directory → not_a_directory.
   If the user of the process cannot write to it → not_writable.
2. Write `<path>/repos.json`: a JSON list with one ReposFileEntry per
   Repository with mirroring_enabled true, in the order of the ids. The
   url is the external_url. The auth_token is the auth_token, or the
   empty text.
3. Write `Settings saved at <path>/repos.json.` to standard output.

POSTCONDITIONS:
- the database is not changed

ERRORS:
- not_a_directory: `<path> is not a directory.` Exit code 1.
- not_writable: `<path> is not writable by user <user>.` Exit code 1.

## BEHAVIOR: export-repos
Constraint: required

`rmt-cli export repos PATH`. Mirrors the repositories that `repos.json`
names into the directory, for a host that cannot reach the repositories.

INPUTS:
```
path: string
```

OUTPUTS:
```
files in the directory, log lines on standard output
ExitCode
```

PRECONDITIONS:
- start-up ended without an error

STEPS:
1. Make the path absolute. If it is not a directory → not_a_directory.
   If the user of the process cannot write to it → not_writable.
2. Run mirror-product-tree into the path. On failure, log
   `Failed to export the SUSE Manager product tree: <message>`, level
   warn.
3. If the directory has no file `repos.json` → no_repos_file.
4. Read `repos.json` as a list of ReposFileEntry.
5. For each entry, find the Repository with the external_url of the
   entry.
   a. Without one, write
      `repository by URL <url> does not exist in database` to standard
      error and go on.
   b. Run mirror-one-repository for the Repository. The MirrorRun has
      the path as base_dir, airgapped true, and mirror_sources from
      `mirroring.mirror_src`.
   c. On failure, write the message to standard error and go on.

POSTCONDITIONS:
- the database is not changed. last_mirrored_at stays as it is.
- the directory has `suma/product_tree.json`, and each repository below
  its local_path

ERRORS:
- not_a_directory: `<path> is not a directory.` Exit code 1.
- not_writable: `<path> is not writable by user <user>.` Exit code 1.
- no_repos_file: `<path>/repos.json does not exist.` Exit code 1.

## BEHAVIOR: systems-list
Constraint: required

`rmt-cli systems list`, also `rmt-cli systems ls`. Shows registered
systems.

INPUTS:
```
limit:           integer        // --limit, -l; default 20
all:             boolean        // --all, -a
proxy_byos_mode: boolean        // --proxy-byos-mode
csv:             boolean        // --csv
```

OUTPUTS:
```
a table or CSV on standard output
ExitCode 0
```

PRECONDITIONS:
- start-up ended without an error

STEPS:
1. If the database has no System, write
   `There are no systems registered to this RMT instance.` to standard
   error and end.
2. Take the systems. With `proxy_byos_mode`, keep those with the
   proxy_byos_mode byos. Order them by id, highest first. Without `all`,
   keep the first `limit` of them.
3. A row has the login, the hostname, registered_at and last_seen_at as
   shown times, and the products. The products are one entry per
   Activation of the System, in the order of the Activation ids. An
   entry is the product string of the Product. For an Activation with a
   Subscription, a second line `(Regcode: <regcode>)` follows.
4. With `csv`, write the rows with render-csv. The columns are `Login`,
   `Hostname`, `Registration time`, `Last seen` and `Products`. The
   entries of the products are joined with one space.
5. Without `csv`, write the rows with render-table and the same
   columns. Each entry of the products starts a new line of the cell.
   Without a row, write nothing.
6. Without `csv` and without `all`, write
   `Showing last <limit> registrations. Use the '--all' option to see all registered systems.`
   to standard output.

POSTCONDITIONS:
- the database is not changed

ERRORS:
- none

## BEHAVIOR: systems-scc-sync
Constraint: required

`rmt-cli systems scc-sync`. Sends the registered systems to SCC, and
tells SCC which systems were removed.

INPUTS:
```
options: GlobalOptions
```

OUTPUTS:
```
log lines on standard output
ExitCode
```

PRECONDITIONS:
- start-up ended without an error

STEPS:
1. If `scc.sync_systems` of the Configuration is false, log
   `Syncing systems to SCC is disabled by the configuration file, exiting.`,
   level warn, and end with the exit code 0.
2. If `scc.username` or `scc.password` has no value → scc_credentials.
3. Take the systems to send: every System whose scc_registered_at is
   none or earlier than its last_seen_at. A System with the
   proxy_byos_mode byos is not sent.
4. Log `Syncing <n> updated system(s) to SCC`, level info.
5. Send the systems in the order of their ids, in batches of 50. One
   batch is one request `PUT /organizations/systems` with scc-request.
   Its body is `{"systems":[...]}` with one SystemPayload per System.
   The answer is `{"systems":[...]}` with one SccSystemResult per System
   that SCC stored.
6. A SystemPayload has these members:
   a. Always: login, password, last_seen_at and created_at.
   b. system_token, with the id of the System as value, when the System
      has a system_token.
   c. When scc_registered_at is none: hostname, products with one
      ProductPayload per Activation, and hwinfo with the JSON value of
      system_information when the System has one.
   d. online_at with one UptimePayload per SystemUptime, when the
      System has one.
   e. system_profiles when the System has a Profile. The key is the
      profile_type. The data of a Profile is sent only with the first
      System of the batch that has the Profile.
7. If SCC answers a batch with the status 413: log
   `Hit payload limit with: <batch size>`, level info. Take the new
   batch size from the header `X-Payload-Entities-Max-Limit`. Start
   step 5 again with all systems.
8. If step 5 fails for another reason: log
   `Failed to sync systems: <message>`, level error, and go on with
   step 11.
9. If the answers do not have every login of step 3, log
   `Couldn't sync <n> systems.`, level info, with the number of missing
   logins.
10. For each SccSystemResult, find the System: by its id when the
    result has a system_token, and by its login in every other case.
    Set scc_system_id to the id of the result and scc_registered_at to
    Now(). A result without a System is ignored.
11. For each DeregisteredSystem: log
    `Syncing de-registered system <scc_system_id> to SCC`, level info.
    Send `DELETE /organizations/systems/<scc_system_id>` with
    scc-request. The status 404 counts as success. On another failure →
    the error of scc-request. Then delete the row.

POSTCONDITIONS:
- a System that SCC stored is not sent again before it changes or is
  seen again
- the passwords of the systems go to SCC only, and not to the log

ERRORS:
- scc_credentials: see report-failure. Exit code 3.
- every error of scc-request, for step 11

## BEHAVIOR: systems-remove
Constraint: required

`rmt-cli systems remove TARGET`, also `rmt-cli systems rm TARGET`.
Removes one System.

INPUTS:
```
target: string                  // the login of the System
```

OUTPUTS:
```
one line on standard output
ExitCode
```

PRECONDITIONS:
- start-up ended without an error

STEPS:
1. Find the System with the login. Of several, take the one with the
   lowest id. If there is none → not_found.
2. Run delete-system for it; on failure → cannot_remove.
3. Write `Successfully removed system with login <login>.` to standard
   output.

POSTCONDITIONS:
- the credentials of the removed System do not work any more at
  rmt-server

ERRORS:
- not_found: `System with login <login> not found.` Exit code 1.
- cannot_remove: `System with login <login> cannot be removed.` Exit
  code 1.

## BEHAVIOR: systems-purge
Constraint: required

`rmt-cli systems purge`. Removes the systems that did not contact RMT
for a long time.

INPUTS:
```
before:       string or none    // --before, -b: a date in one of the forms of step 1
confirmation: boolean           // --confirmation, --no-confirmation; default true
quiet:        boolean           // --quiet, -q; default false
```

OUTPUTS:
```
text on standard output
ExitCode
```

PRECONDITIONS:
- start-up ended without an error

STEPS:
1. The date is the date that `before` names. `before` has one of the
   forms of the table below; if it has another form, or if it names a
   day or a time that does not exist → bad_date. Without `before`, or
   with an empty one, the date is the day three months before today. A
   System matches when its last_seen_at is earlier than the start of
   that date in UTC. A System without last_seen_at does not match.
2. Without `quiet`:
   a. Collect the ids of the matching systems, highest first, 500 at a
      time. After each 500 or fewer, write
      `<n> systems last seen before <date>` with the number so far.
   b. If the collection fails, write
      `Could not get all systems last seen before <date>: <failure>`
      and go on with the ids so far.
   c. Without an id: if the collection did not fail, write the message
      of step 6 to standard error. End.
   d. Write the table of systems-list for these systems.
3. With `confirmation`, write
   `Do you want to delete all the matching systems that contacted this RMT before <date>? (y/n) `
   without a line break, and read a line. Small and capital letters
   count the same. `y` goes on. `n` ends the command. For every other
   answer, write `Please answer y/n` to standard error and ask again.
   In another language, the two answers are the texts of the catalog
   entries `y` and `n`, for example `j` and `n` in German. The question
   and the line on standard error show these two texts (see
   message-text).
4. Delete, 500 systems at a time. One group is one transaction with
   delete-system for each System. A group that fails is tried up to
   three times. Before a new try, write
   `Error while purging systems: <failure>. Attempt <i>/3, retrying in 5 seconds`
   and wait 5 seconds.
   a. With `quiet`: delete the matching systems. After each group,
      write `<n> systems destroyed` with the number so far. If a group
      fails three times, write
      `Could not delete all systems last seen before <date>: <message>`.
   b. Without `quiet`: delete the systems with the ids of step 2. After
      each group, unless none is left, write
      `<n> systems to be deleted` with the number that is left. If a
      group fails three times, write
      `Error while purging the systems: <failure>, all <total> systems could not be removed, <n> systems still in the database`.
5. If no group failed and no System was deleted, write the message of
   step 6 to standard error and end.
6. The message for no match is
   `No systems to be purged on this RMT instance. All systems have contacted RMT after <date>.`
7. If a System was deleted, write
   `Purged all systems that have not contacted this RMT since <date>.`
   When a group failed, the line has `some` in place of `all`.
8. If a group failed, and the collection of step 2 failed or did not
   run, write
   `Systems that have not contacted this RMT since <date> may still be in this RMT`.

The forms of `before`. YYYY is a year with four digits. MM is a month
and DD a day, each with one or two digits. Mon is the English name of a
month or its first three letters, in any case of letters:

| Form | Example |
|---|---|
| YYYY-MM-DD | `2022-02-28` |
| YYYYMMDD, with eight digits | `20220228` |
| YYYY/MM/DD | `2022/02/28` |
| DD.MM.YYYY | `28.02.2022` |
| DD/MM/YYYY, with the day first | `28/02/2022` |
| DD Mon YYYY, also with `-` in place of the spaces | `28 Feb 2022`, `28-Feb-2022` |
| Mon DD YYYY, also with a comma after the day | `Feb 28 2022`, `February 28, 2022` |
| YYYY-MM-DD, then `T` or a space, then a time | `2022-02-28T10:11:12+01:00`, `2022-02-28 10:11:12` |
| the output of `date -R` | `Mon, 28 Feb 2022 10:11:12 +0100` |
| the output of `date` in the C locale | `Mon Feb 28 10:11:12 CET 2022` |

A time is `HH:MM` or `HH:MM:SS`. It can have a fraction of the second
after `.` or `,`. A zone can follow: `Z`, an offset such as `+01:00` or
`+0100`, or a name of letters such as `UTC`, with or without a space in
front. In the last form, a day below 10 can have a space in place of
the first digit. rmt-cli does not compare the name of the weekday with
the date. Spaces at the start and at the end of the value are ignored.

The date is the day that the value shows. The time and the zone are not
used, and no time is changed to another zone. RMT 3.2.0 accepts these
forms too. It also accepts forms that this list does not have, for
example `28` for a day of the current month, and `22-02-28` for a day
in the year 22.

All lines go to standard output unless a step says otherwise. `<date>`
has the form YYYY-MM-DD. `<failure>` is the kind of the failure and its
text, with one space between them.

POSTCONDITIONS:
- a System that contacted RMT on the date or later is not removed

ERRORS:
- bad_date: `The given date does not follow the proper format. Ensure it follows this format '<year>-<month>-<day>'.`
  Exit code 1.

## BEHAVIOR: clean-packages
Constraint: required

`rmt-cli clean packages`. Removes package files that the metadata of
their repository does not name any more.

INPUTS:
```
non_interactive: boolean        // --non-interactive, -n
dry_run:         boolean        // --dry-run
verbose:         boolean        // --verbose, -v
```

OUTPUTS:
```
text on standard output
ExitCode
```

PRECONDITIONS:
- start-up ended without an error

STEPS:
1. Write a line break, then
   `ESC[1mScanning the mirror directory for 'repomd.xml' files...ESC[0m`
   and a line break.
2. Find every file `repomd.xml` below the mirror directory, ordered by
   path. Without one, write
   `ESC[31;1mRMT found no repomd.xml files. Check if RMT is properly configured.ESC[0m`
   and a line break, and end.
3. Write `RMT found repomd.xml files: <files>.` and
   `Now, it will parse all repomd.xml files, search for dangling packages on disk and clean them.`
   `<files>` is `1 file` or `<n> files`.
4. Without `non_interactive`, write the block below and read one line.
   Drop the white space at its ends. If it is not `yes`, write an empty
   line and `Clean cancelled.`, and end. In another language, the
   answer is the text of the catalog entry `yes`, for example `ja` in
   German. The block shows that text in place of `yes` (see
   message-text).

```

ESC[1mThis can take several minutes. Would you like to continue and clean dangling packages?ESC[0m
  Only 'yes' will be accepted.
  ESC[1mEnter a value:ESC[0m
```

   The last line has one space after `ESC[0m` and no line break.
5. For each `repomd.xml`, the repository directory is the directory
   above the directory of the file. Read the metadata files of the type
   primary that the `repomd.xml` names, from the repository directory.
   With `mirroring.mirror_drpm` true, read those of the type deltainfo
   too. The expected files are the package files that these metadata
   files name. On a failure to read → bad_metadata.
6. The dangling files of a repository directory are files below it
   with a name that ends with `.rpm` or `.drpm`. They are not expected,
   and they are old enough. A file is old enough when it was changed 48
   hours ago or earlier. With `mirroring.mirror_drpm` false, a file
   that ends with `.drpm` is always old enough.
7. The size of a dangling file counts only when this run has seen as
   many dangling files with its inode as the file has links. A file
   that does not count is called a hard link, and its size is 0.
8. Without `dry_run`, remove the dangling files, and delete the
   DownloadedFile rows that have their paths as local_path.
9. For each repository directory with dangling files, write:
   a. A line break, `ESC[1mDirectory: <directory>ESC[0m` and a line
      break.
   b. With `verbose`, one line per file, after two spaces:
      `Cleaned '<file>' (<human size>), <entries>.` The file is shown
      relative to the repository directory. A hard link has
      `, hardlink` after the size.
   c. `Cleaned <files> (<human size>), <entries>.` with the sums for the
      directory.
10. If no dangling file was found, write a line break,
    `ESC[32;1mNo dangling packages have been found!ESC[0m` and a line
    break.
11. In every other case, write a line break, a line of 80 `-`,
    `ESC[32;1mTotal: cleaned <files> (<human size>), <entries>.ESC[0m`
    and a line break.

`<entries>` is `1 database entry` or `<n> database entries`. With
`dry_run`, the lines are the same, and they give what a run without it
removes.

POSTCONDITIONS:
- a file that the current metadata of its repository names is never
  removed
- the Repository rows are not changed

ERRORS:
- bad_metadata: the text of the failure. Exit code 1.

## BEHAVIOR: version
Constraint: required

`rmt-cli version`, also `rmt-cli --version` and `rmt-cli -v`.

INPUTS:
```
debug: boolean                  // the option --debug, -d
```

OUTPUTS:
```
one line on standard output, or two lines with debug
ExitCode 0
```

PRECONDITIONS:
- start-up ended without an error

STEPS:
1. Write the Version of this specification and a line break to standard
   output. The line has the version number and nothing else, as in RMT
   3.2.0. A script can read it.
2. With `debug`, write a second line: `Spec-SHA256: `, the SHA-256
   checksum of this specification in 64 hexadecimal digits, and a line
   break. The deployment template defines how this checksum is
   computed.

POSTCONDITIONS:
- the command needs no database server

ERRORS:
- none

## BEHAVIOR: help
Constraint: required

`rmt-cli help`, and the other forms that parse-command-line names. Shows
the commands of a group, or the use of one command.

INPUTS:
```
words: list of string           // the group or the command; empty for the top level
```

OUTPUTS:
```
text on standard output
ExitCode
```

PRECONDITIONS:
- start-up ended without an error

STEPS:
1. Find the group or the command that the words name, with the rules of
   parse-command-line for prefixes and other names; if there is none →
   unknown_command.
2. For a group, write:
   a. The line `Commands:`.
   b. One line per command of the group, in the order of the command
      table. The line has two spaces, the usage, spaces up to the
      length of the longest usage of the group, two spaces, `# ` and
      the description.
   c. An empty line.
   d. For a group with options of its own, the options block of step 4
      and an empty line. The top level has the option `-d`. The group
      `mirror` has its three options.
   e. `Run 'rmt-cli help [COMMAND]' for more information on a command and its subcommands.`
   f. An empty line, then
      `Do you have any suggestions for improvement? We would love to hear from you!`
      and `Check out https://github.com/SUSE/rmt/issues/new`.
3. For a command, write:
   a. The line `Usage:`, then two spaces and the usage, then an empty
      line.
   b. For a command with options, the options block of step 4 and an
      empty line. A command of the top level has the option `-d`. A
      command of the group `mirror` has the three options of the group.
   c. For a command with a long description: the line `Description:`
      and the long description, each line after two spaces.
   d. For every other command: the description.
4. The options block is the line `Options:` and one line per option, in
   the order of the options table:
   a. Two spaces. Then the short name with `, ` after it, when the
      option has one. When another option of the block has a short name
      and this one has none, four spaces stand in its place.
   b. For a boolean option: `[--name], [--no-name], [--skip-name]`. For
      a text option: `[--name=NAME]`, with the name in capital letters
      and `_` for `-`. For a number option: `[--name=N]`.
   c. Spaces up to the longest text of step b in the block, two spaces,
      `# ` and the description.
   d. For an option with a default that is not empty, one more line
      with `# Default: <value>`. Its `#` is below the `#` of the line
      above.

POSTCONDITIONS:
- the database is not used

ERRORS:
- unknown_command: `Could not find command "<word>".` on standard error.
  Exit code 1.

## BEHAVIOR/INTERNAL: parse-command-line
Constraint: required

Finds the command, its options and its arguments in the words of the
command line.

INPUTS:
```
words: list of string           // the command line after the program name
```

OUTPUTS:
```
the command, its options, its arguments, GlobalOptions
```

PRECONDITIONS:
- none

STEPS:
1. Take `-d` and `--debug` out of the words, at every position. They
   set `debug` to true. `--no-debug` and `--skip-debug` set it to false.
2. Without a word, the command is help for the top level.
3. Look up the first word in the top level. Look up each next word in
   the group that the word before it named. Stop when a command is
   found. The lookup of a word in a group:
   a. A name of the group that is equal to the word is taken. The names
      are the command words of the command table, the other names of
      the table, and `help`.
   b. Without an equal name, take the names that start with the word.
      If they all belong to one command, that command is taken.
   c. If they belong to several commands → ambiguous_command.
   d. If no name starts with the word → unknown_command.
4. A group without a next word is help for the group. The group
   `mirror` is the exception. Its command is `all` in two cases:
   without a next word, and with a next word that is no name of the
   group. That word is then an argument.
5. The word `help` in a group is help for the group. With a next word,
   it is help for the command of the group that the word names. At the
   top level, `help` with a group name is help for that group, and later
   words are ignored.
6. `--help` and `-h` after a group name are help for the group, or for
   the command of the group when the words name one. Alone, they are
   help for the top level. After a command of the top level, they are
   ordinary words.
7. Read the options of the command from the options table. Options can
   stand before, between and after the arguments. An option word has
   one of these forms, as in RMT 3.2.0:
   a. `--name`, or the short name `-x` of the options table. A short
      name stands for its option.
   b. `--name=value` or `-x=value`. The text after `=` is the value of
      the option.
   c. `-x` and a number in the same word, for the short name of a
      number option. `-l5` is `-l 5`. The number is digits, also with a
      point between them.
   d. `-` and two or more letters, when at least one letter is a short
      name of the command. The word stands for one short option per
      letter, in the same order: `-nv` is `-n -v`. A letter that is no
      short name of the command gives the argument `-` and that letter.
      The letter `d` is the short name of `--debug` for every command.
   e. The word `--` ends the options. It is left out, and every word
      after it is an argument.
8. Find the value of each option:
   a. A boolean option is true. `--no-name` and `--skip-name` are
      false. A boolean option can have a value, after `=` or as the
      next word. `true`, `TRUE`, `t` and `T` give true. `false`,
      `FALSE`, `f` and `F` give false. With such a value, the value
      decides. Another text after `=` is an argument. Another next word
      is not a value of the option.
   b. A text option and a number option take the text after `=` as
      their value. Without `=`, they take the next word. If no word
      follows, or the next word starts with `-` → missing_value.
   c. If the value of a number option is not a whole number of 0 or
      more → bad_number.
   d. When an option stands more than once, the last one counts.
9. Every other word is an argument, also a word that starts with `-`.
10. If the number of arguments does not fit the command table →
    wrong_arguments.

The command table. `LIST` stands for zero or more arguments, and every
other name in capital letters for exactly one:

| Usage | Other names | Description |
|---|---|---|
| `rmt-cli sync` | | Sync database with SUSE Customer Center |
| `rmt-cli products` | | List and modify products |
| `rmt-cli repos` | | List and modify repositories |
| `rmt-cli mirror` | | Mirror repositories |
| `rmt-cli import` | | Import commands for Offline Sync |
| `rmt-cli export` | | Export commands for Offline Sync |
| `rmt-cli systems` | | List and manipulate registered systems |
| `rmt-cli clean` | | Clean dangling files and their database entries |
| `rmt-cli version` | `--version`, `-v` | Show RMT version |
| `rmt-cli products list` | `ls` | List products which are marked to be mirrored. |
| `rmt-cli products enable TARGETS` | | Enable mirroring of product repositories by a list of product IDs or product strings. |
| `rmt-cli products disable TARGETS` | | Disable mirroring of product repositories by a list of product IDs or product strings. |
| `rmt-cli products show TARGET` | | Displays product with all its repositories and their attributes. |
| `rmt-cli repos custom` | | List and modify custom repositories |
| `rmt-cli repos list` | `ls` | List repositories which are marked to be mirrored |
| `rmt-cli repos clean` | | Removes locally mirrored files of repositories which are not marked to be mirrored |
| `rmt-cli repos enable IDS` | | Enable mirroring of repositories by a list of repository IDs |
| `rmt-cli repos disable IDS` | | Disable mirroring of repositories by a list of repository IDs |
| `rmt-cli repos custom add URL NAME` | | Creates a custom repository. |
| `rmt-cli repos custom list` | `ls` | List all custom repositories |
| `rmt-cli repos custom enable ID` | | Enable mirroring of custom repositories by a list of IDs |
| `rmt-cli repos custom disable ID` | | Disable mirroring of custom repository by a list of IDs |
| `rmt-cli repos custom remove ID` | `rm` | Remove a custom repository |
| `rmt-cli repos custom products ID` | | Shows products attached to a custom repository |
| `rmt-cli repos custom attach ID PRODUCT_ID` | | Attach an existing custom repository to a product |
| `rmt-cli repos custom detach ID PRODUCT_ID` | | Detach an existing custom repository from a product |
| `rmt-cli mirror all` | | Mirror all enabled repositories |
| `rmt-cli mirror repository IDS` | | Mirror enabled repositories with given repository IDs |
| `rmt-cli mirror product IDS` | | Mirror enabled repositories for a product with given product IDs |
| `rmt-cli import data PATH` | | Read SCC data from given path |
| `rmt-cli import repos PATH` | | Mirror repos from given path |
| `rmt-cli export data PATH` | | Store SCC data in files at given path |
| `rmt-cli export settings PATH` | | Store repository settings at given path |
| `rmt-cli export repos PATH` | | Mirror repos at given path |
| `rmt-cli systems list` | `ls` | List registered systems. |
| `rmt-cli systems scc-sync` | `scc_sync` | Forward registered systems data to SCC |
| `rmt-cli systems remove TARGET` | `rm` | Removes a system and its activations from RMT |
| `rmt-cli systems purge` | | Removes inactive systems |
| `rmt-cli clean packages` | | Clean dangling package files, based on current repository data. |

`TARGETS` and `IDS` are `LIST` arguments. So is the `ID` of
`repos custom enable` and of `repos custom disable`. The order of the
rows is the order of the commands in the help of a group.

The options table:

| Command | Option | Short | Kind | Default | Description |
|---|---|---|---|---|---|
| every command | `--debug` | `-d` | boolean | | Enable debug output |
| `products list` | `--all` | `-a` | boolean | | List all products, including ones which are not marked to be mirrored |
| `products list` | `--release-stage` | `-r` | text | | beta, released |
| `products list` | `--csv` | | boolean | | Output data in CSV format |
| `products list` | `--name` | | text | empty | Product name (e.g., Basesystem, SLES) |
| `products list` | `--version` | | text | empty | Product version (e.g., 15, 15.1, '12 SP4') |
| `products list` | `--arch` | | text | empty | Product architecture (e.g., x86_64, aarch64) |
| `products enable` | `--all-modules` | | boolean | | Enables all free modules for a product |
| `repos list` | `--all` | `-a` | boolean | | List all repositories, including ones which are not marked to be mirrored |
| `repos list` | `--csv` | | boolean | | Output data in CSV format |
| `repos clean` | `--confirmation` | | boolean | true | Ask for confirmation or do not ask for confirmation and require no user interaction |
| `repos custom add` | `--id` | | text | | Provide a custom ID instead of allowing RMT to generate one. |
| `repos custom list` | `--csv` | | boolean | | Output data in CSV format |
| `repos custom products` | `--csv` | | boolean | | Output data in CSV format |
| `mirror`, all three commands | `--do-not-raise-unpublished` | | boolean | | Do not fail the command if product is in alpha or beta stage |
| `mirror`, all three commands | `--revalidate` | | boolean | | Check all package files, even if repodata did not change (--no-revalidate: only changed). Overrides mirroring.revalidate_repodata |
| `mirror`, all three commands | `--verify-checksums` | | boolean | | Also compare SHA256 checksums of local packages, not only file sizes. Implies --revalidate. Overrides mirroring.verify_checksums |
| `systems list` | `--limit` | `-l` | number | 20 | Number of systems to display |
| `systems list` | `--all` | `-a` | boolean | | List all registered systems |
| `systems list` | `--proxy-byos-mode` | | boolean | | Filter BYOS systems using RMT as a proxy |
| `systems list` | `--csv` | | boolean | | Output data in CSV format |
| `systems purge` | `--before` | `-b` | text | | Remove systems before the given date (format: "<year>-<month>-<day>") |
| `systems purge` | `--confirmation` | | boolean | true | Ask for confirmation or do not ask for confirmation and require no user interaction |
| `systems purge` | `--quiet` | `-q` | boolean | false | do not show system details before deletion |
| `clean packages` | `--non-interactive` | `-n` | boolean | | Do not ask anything; use default answers automatically. Default: false |
| `clean packages` | `--dry-run` | | boolean | | Run the clean process without actually removing files. |
| `clean packages` | `--verbose` | `-v` | boolean | | List files during the cleaning process. |

A boolean option without a default is not set when the command line does
not have it. For `--revalidate` and `--verify-checksums` this differs
from false (see mirror-repositories).

The long descriptions, for help. Paragraphs are separated by an empty
line. rmt-cli does not wrap them.

`products enable`:

```
Enable mirroring of product repositories by a list of product IDs or product strings.

Examples:

$ rmt-cli products enable SLES/15

$ rmt-cli products enable 1575

$ rmt-cli products enable SLES/15/x86_64 1743

$ rmt-cli products enable --all-modules SLES/15
```

`products disable` has the same text with `Disable` and `disable`, and
without the last example. `products show`:

```
Displays product with all its repositories and their attributes.

Examples:

$ rmt-cli products show SLES/15/x86_64
```

`repos enable`. `repos disable` has the same text with `Disable` and
`disable`:

```
Enable mirroring of repositories by a list of repository IDs

Examples:

$ rmt-cli repos enable 2526

$ rmt-cli repos enable 2526 3263
```

`repos custom add`:

```
Creates a custom repository.

Examples:

$ rmt-cli repos custom add https://download.opensuse.org/repositories/Virtualization:/containers/SLE_12_SP3/ Virtualization:Containers

$ rmt-cli repos custom add https://download.opensuse.org/repositories/Virtualization:/containers/SLE_12_SP3/ Virtualization:Containers --id containers_sle_12_sp3`

$ rmt-cli repos custom add https://download.example.com?some_auth_token
```

`repos custom enable`. `repos custom disable` has the same text with
`Disable` and `disable`:

```
Enable mirroring of custom repositories by a list of IDs

Examples:

$ rmt-cli repos custom enable e133a7b26a7701b1d65a61683e50512b

$ rmt-cli repos custom enable e133a7b26a7701b1d65a61683e50512b 7726fb7f1954d786860426b47748856c
```

`export repos`:

```
Run this command on an online RMT.

The specified PATH must contain a repos.json file. An offline RMT can create this file with the command 'rmt-cli export settings'.

RMT will mirror the specified repositories in repos.json to PATH, usually a portable storage device.
```

`systems remove`:

```
Removes a system and its activations from RMT.

To target a system for removal, use the command "rmt-cli systems list" for a list of systems with their corresponding logins.

Examples:

$ rmt-cli systems remove SCC_e740f34145b84523a184ace764d0d597
```

`systems purge`:

```
Removes old systems and their activations if they are inactive.

By default, inactive systems are those that have not contacted RMT in any way in the past 3 months. You can override this with the '-b / --before' flag.

The command will list the candidates for removal and will ask for confirmation. You can tell this subcommand to go ahead without asking with the '--no-confirmation' flag.

Examples:

$ rmt-cli systems purge --no-confirmation --before 2022-02-28
```

`clean packages`:

```
Clean dangling package files based on current repository metadata.

This command scans the mirror directory for 'repomd.xml' files, parses the metadata files, and compares their content with files on disk. Files not listed in the metadata and at least 2 days old are considered dangling.

Then, it removes all dangling files from disk along with any associated database entries.
```

POSTCONDITIONS:
- the same words always give the same command, options and arguments

ERRORS:
- unknown_command: `Could not find command "<word>".`
- ambiguous_command: `Ambiguous command <word> matches [<names>]`, with
  the names in the order of the alphabet, joined with `, `
- missing_value: `No value provided for option '--<name>'`
- bad_number: `Expected numeric value for '--<name>'; got "<value>"`
- wrong_arguments: two lines. The first is
  `ERROR: "<command>" was called with no arguments` or
  `ERROR: "<command>" was called with arguments [<arguments>]`. Each
  argument is in double quotes, and they are joined with `, `. The
  second is `Usage: "<usage>"`. `<command>` is the usage without the
  argument names.

rmt-cli writes these messages to standard error and ends with the exit
code 1. start-up runs before parse-command-line, so an error of start-up
comes first.

## BEHAVIOR/INTERNAL: start-up
Constraint: required

Prepares the process. It is the first step of every run, also of a run
for `help` or `version`, and of a run with a wrong command line.

INPUTS:
```
the environment variable RMT_TEST_ROOT
the environment variables LANG and LC_CTYPE   // for select-language
```

OUTPUTS:
```
Configuration, the host login, the user of the process, the language
```

PRECONDITIONS:
- none

STEPS:
1. Run select-language. rmt-cli writes every message of the run in the
   language that it gives, also the error messages of the next steps
   (see message-text).
2. Run load-configuration; on failure → the error of load-configuration.
3. Read the host login from the file
   `/etc/zypp/credentials.d/SCCcredentials`: the text after `username=`
   in the first line that has it. A file that is absent or cannot be
   read gives the empty login.
4. If the user of the process is root, change the group of the process
   to `nginx` and its user to `_rmt`; on failure → no_privilege_drop.
5. If the mirror directory exists and the user cannot write to it →
   mirror_dir_not_writable.
6. If the host login is empty and the credentials file of step 3 exists
   and cannot be read, write two lines to standard error and go on:
   `Credentials file (/etc/zypp/credentials.d/SCCcredentials) is not readable by user '<user>'`
   and `Run as root or adjust the permissions.`
7. If the configuration file has no key `database` → no_database.
8. When the process gets the signal SIGINT or SIGTERM while a command
   runs, the command stops at once. The cleanup steps of the behaviors
   that are in work still run: step 4 of mirror-one-repository, step 4
   of verify-signature and step 3 of run-locked. After that:
   a. after SIGINT → interrupted.
   b. after SIGTERM the process writes no message and ends by the
      signal. A shell shows the exit status 143 for it.

RMT_TEST_ROOT. When this environment variable has a value, it names a
directory. rmt-cli then puts this directory in front of every absolute
path of this specification. These are the paths of the configuration
file, the credentials file, the mirror directory, the directory `suma`,
the file `system_uuid` and the catalog directory. The variable is for
tests only, and it changes nothing else. The messages with
`/etc/rmt.conf` in their text keep that text. The variable does not
change the path of a database file or of the socket file of a database
server.

A process that starts as the user root ignores the variable. It works
with the paths of this specification, and it writes no message about
the variable. So no environment variable moves the files of a run with
the rights of root.

POSTCONDITIONS:
- from step 4 on, the process does not run as root
- no database connection is open yet

ERRORS:
- no_privilege_drop: `Cannot change to user '_rmt' and group 'nginx'.`
  on standard error. Exit code 1.
- mirror_dir_not_writable: two lines on standard error,
  `Mirroring base directory (<directory>) is not writable by user '<user>'`
  and `Run as root or adjust the permissions.` Exit code 1.
- no_database: two lines on standard error,
  `Error loading database config.` and
  `Please make sure that /etc/rmt.conf is readable by the rmt process and has your database configured.`
  Exit code 1.
- interrupted: an empty line and
  `Interrupted! You might need to rerun this command to have a consistent state.`
  on standard error. Exit code 1.

## BEHAVIOR/INTERNAL: select-language
Constraint: required

Finds the language of the messages of a run. RMT 3.2.0 finds it in the
same way.

INPUTS:
```
the environment variables LANG and LC_CTYPE
```

OUTPUTS:
```
Language: en | de | fr | ja | es | pt_BR | zh_CN
```

PRECONDITIONS:
- none

STEPS:
1. If the variable `LANG` is set, take its value, also when the value
   is empty. In every other case take the value of `LC_CTYPE`. If
   neither variable is set, the language is `en`.
2. Take the name at the start of the value. The name is two or more of
   the letters `a` to `z`, as many as the value has there. When `_` and
   two or more of the letters `A` to `Z` follow, they belong to the
   name. The name then has as many of these letters as the value has
   there. If the value does not start with such a name, the language
   is `en`.
3. If the name is one of the seven languages, it is the language.
4. If the first two letters of the name are one of the seven
   languages, they are the language.
5. In every other case, the language is `en`.

Values and their results:

| Value | Name | Language |
|---|---|---|
| `de_DE.UTF-8` | `de_DE` | `de` |
| `de` | `de` | `de` |
| `pt_BR.UTF-8` | `pt_BR` | `pt_BR` |
| `pt_PT.UTF-8` | `pt_PT` | `en` |
| `zh_CN.GB18030` | `zh_CN` | `zh_CN` |
| `zh_TW.UTF-8` | `zh_TW` | `en` |
| `ja_JP.eucJP` | `ja_JP` | `ja` |
| `es_419` | `es` | `es` |
| `french` | `french` | `fr` |
| `german` | `german` | `en` |
| `C`, `C.UTF-8`, `POSIX` and the empty value | none | `en` |

The seven languages are English (`en`), German (`de`), French (`fr`),
Japanese (`ja`), Spanish (`es`), Brazilian Portuguese (`pt_BR`) and
Simplified Chinese (`zh_CN`). rmt-cli does not read the variables
`LC_ALL`, `LC_MESSAGES` and `LANGUAGE`. RMT 3.2.0 does not read them.
The value can name a character set, such as `eucJP`. rmt-cli does not
use that part (see message-text).

POSTCONDITIONS:
- the language is one of the seven languages
- the language does not change during a run

ERRORS:
- none

## BEHAVIOR/INTERNAL: load-configuration
Constraint: required

Reads the Configuration from the file `/etc/rmt.conf`.

INPUTS:
```
none
```

OUTPUTS:
```
Configuration
```

PRECONDITIONS:
- none

STEPS:
1. Read the file. A file that is absent or cannot be read gives a
   Configuration with the defaults and without the key `database`.
2. Parse the file as YAML; if it is not YAML, or its top level is not a
   mapping → malformed.
3. Take the values of the keys that Configuration names. A key that is
   absent, or that has no value, gets its default. Other keys are
   ignored.
4. If the file has the key `database` and `database.adapter` is not
   `mysql2`, `postgresql` or `sqlite3` → unknown_adapter.
5. With `sqlite3`, if `database.database` is not an absolute path →
   bad_database_path.
6. With `mysql2` and `postgresql`, if `database.port` has a value that
   is not an integer from 1 to 65535 → bad_database_port.
7. `mirroring.mirror_drpm`, `mirror_src`, `revalidate_repodata` and
   `verify_checksums` are false for the YAML values false and 0, and
   for the texts `0`, `f`, `F`, `false`, `FALSE`, `off` and `OFF`. Every
   other value is true.
8. `mirroring.dedup_method` is copy for the value `copy`, and hardlink
   for every other value.
9. `scc.sync_systems` is false for the YAML value false only.
   `http_client.verbose` is true for the YAML value true only.
10. `mirroring.redirect_repo_hosts` counts only when it is a list of
    texts with at least one entry.

rmt-cli uses these parts of the Configuration: `database`, `scc`,
`mirroring`, `http_client` and `log_level.cli`. The other parts are for
rmt-server.

POSTCONDITIONS:
- the file is not changed

ERRORS:
- malformed: `The configuration file /etc/rmt.conf is not a YAML mapping.`
  on standard error. Exit code 1.
- unknown_adapter: `Unknown database adapter <value>. Use mysql2, postgresql or sqlite3.`
  on standard error. Exit code 1.
- bad_database_path: `The database file <value> is not an absolute path.`
  on standard error. Exit code 1.
- bad_database_port: `The database port <value> is not a number from 1 to 65535.`
  on standard error. Exit code 1.

## BEHAVIOR/INTERNAL: run-locked
Constraint: required

Makes sure that only one of the commands that change much data runs at a
time: `sync`, the three `mirror` commands, `import data` and
`import repos`.

INPUTS:
```
seconds: integer                // how long to wait for the lock
steps:   the steps to run
```

OUTPUTS:
```
the result of the steps
```

PRECONDITIONS:
- start-up ended without an error

STEPS:
1. Call Database.AcquireLock with the name `rmt-cli` and the seconds; if
   the result is busy → locked.
2. Run the steps.
3. Call Database.ReleaseLock with the name, also when the steps ended
   with an error.

The lock of each engine is in rule 8 of INTERFACES.

POSTCONDITIONS:
- two runs of rmt-cli on one database never run the steps at the same
  time. With MariaDB and PostgreSQL this applies also when they run on
  different hosts.
- a run that ends without ReleaseLock, for example after a crash, does
  not keep the lock
- the commands that do not use run-locked can run at any time

ERRORS:
- locked: `Another instance of this command is already running. Terminate the other instance or wait for it to finish.`
  Exit code 1.
- a DatabaseFailure, as report-failure says

## BEHAVIOR/INTERNAL: report-failure
Constraint: required

Turns the error of a command into a message and an exit code.

INPUTS:
```
the error
debug: boolean
```

OUTPUTS:
```
the message on standard error
ExitCode
```

PRECONDITIONS:
- a command ended with an error

STEPS:
1. Take the message and the exit code from the table below.
2. Write the message and a line break to standard error.
3. With `debug`, write the details that rmt-cli has about the failure
   to standard error. Their form is not defined.
4. End the process with the exit code of the table.

| Error | Message | Exit code |
|---|---|---|
| an error that a behavior of this specification names | its message | its exit code, and 1 when none is given |
| hardlink_failed of check-local-file | `Could not create deduplication hardlink: <source> RIGHT-ARROW <target>.` | 1 |
| DatabaseFailure of the kind AccessDenied | `Cannot connect to database server. Ensure its credentials are correctly configured in '/etc/rmt.conf' or configure RMT with YaST ('yast2 rmt').` | 2 |
| DatabaseFailure of the kind CannotConnect | `Cannot connect to database server. Make sure it is running and its credentials are configured in '/etc/rmt.conf'.` | 2 |
| DatabaseFailure of the kind NoDatabase | `The RMT database has not yet been initialized. Run 'systemctl start rmt-server-migration.service' to set up the database.` | 2 |
| DatabaseFailure of the kind CannotOpen | `Cannot open the database file '<path>'. Make sure that the user '<user>' can read and write it.` | 2 |
| scc_credentials: the SCC credentials have no value, or SCC answers with the status 401 | `The SCC credentials are not configured correctly in '/etc/rmt.conf'. You can obtain them from https://scc.suse.com` | 3 |
| request_failed of scc-request | five lines or more: `SCC API request failed. Error details:`, `Request URL: <url>`, `Response code: <status>`, `Return code: <TransferResult>`, `Response body:`, and the body | 1 |
| every other failure | one line with the text of the failure | 1 |

POSTCONDITIONS:
- the exit code 0 means that the command had no error
- no message has a password

ERRORS:
- none of its own. It reports the errors of the other behaviors.

## BEHAVIOR/INTERNAL: message-text
Constraint: required

Gives the text of a message in the language of the run. rmt-cli uses it
for every message that it writes or logs.

INPUTS:
```
message: the English text of a message of this specification
values:  the values of the message
number:  integer or none        // only for a message with a number
Language                        // from select-language
```

OUTPUTS:
```
text
```

PRECONDITIONS:
- select-language gave the language

STEPS:
1. With the language `en`, the result is the English text with the
   values in it. A message with a number has two English texts. The
   text for one thing is used with the number 1, and the text for
   several things with every other number. End.
2. Look for the entry of the message, first in the catalog file
   `rmt-additions.po` of the language, then in the catalog file `rmt.po`
   of the language. Take the first entry that is usable.
3. Without a usable entry, the result is the English text of step 1.
4. Take the msgstr of the entry. For a message with a number, it is the
   msgstr of the plural form that the language has for the number.
5. Replace each placeholder of the msgstr with its value. Every other
   character of the msgstr stays as it is. A value is put in as it is,
   also when it has the text of a placeholder.

The catalog files. A catalog file is a text file in UTF-8, in the PO
format of GNU gettext. Each of the six other languages has two files
in the catalog directory `/usr/share/rmt/locale`: `<language>/rmt.po`
and `<language>/rmt-additions.po`. `rmt.po` is the catalog of RMT 3.2.0.
`rmt-additions.po` has the entries that this Version adds. DEPLOYMENT
lists the twelve files. rmt-cli reads the two files of the language of
the run, and no other catalog file. It reads these parts of a file:

- An entry has a line `msgid` with a text and a line `msgstr` with a
  text. The msgid is the English text of a message. The msgstr is the
  text of that message in the language of the file.
- The entry of a message with a number has a line `msgid`, a line
  `msgid_plural`, and one line `msgstr[N]` for each plural form. N
  starts at 0.
- A text is between double quotes. It can go on in the next lines, each
  between double quotes. In a text, `\n` is a line break, `\"` is a
  double quote, and `\\` is one backslash.
- The comment lines of an entry stand before its line `msgid`, and each
  starts with `#`. An entry has the flag `fuzzy` when one of them
  starts with `#,` and has the word `fuzzy`.
- The entry with the empty msgid is the header of the file. rmt-cli
  does not use it.

A file that is absent, that rmt-cli cannot read, or that does not have
this form has no entry. rmt-cli writes no message about such a file.

Placeholders. A placeholder is `%{`, a name and `}`. The name is every
character up to the `}`. In a msgid, a placeholder stands where the
message has a value. A text with a space after the `%`, such as
`% {id}`, is no placeholder.

Usable entries. An entry is usable when all of these are true:

- It does not have the flag `fuzzy`.
- The msgstr of step 4 is not empty.
- Every placeholder of that msgstr is also a placeholder of the msgid
  or of the msgid_plural.

The entry of a message. The entry of a message is the entry whose
msgid is the English text of the message, with a placeholder in place
of each value. This specification writes a value as `<name>`. The
names of the values are those of the placeholders of the msgid, and
they can differ from the names in this specification. These rules
apply:

1. A placeholder can stand for one value, for several values with the
   text between them, or for a text that is fixed in this
   specification. In
   `Run 'rmt-cli sync' to synchronize with your SUSE Customer Center data first.`
   the placeholder `%{command}` of the msgid stands for `rmt-cli sync`.
2. When this is true for more than one msgid, the entry is the one
   with the most characters outside its placeholders.
3. The text around a message is not a part of it. Such text is an
   escape sequence, the start of a log line, spaces at the start of a
   line, or the border of a table. rmt-cli adds it after message-text.
4. A value can be the text of another message. rmt-cli gets that text
   from message-text first. Then it puts the text into the outer
   message. In `Error while mirroring metadata: <error>`, the error is
   the message of a failure, in the language of the run.
5. Some texts of this specification are given as another text with
   other words. Each of them is a message of its own. The description
   of `repos disable` has the msgid
   `Disable mirroring of repositories by a list of repository IDs`.
6. The six languages have the same msgids. So a message has its entry
   in every language, or in none.

Plural forms. The number selects one msgstr of an entry with
`msgid_plural`:

| Language | Plural forms | The form for the number n |
|---|---|---|
| `de`, `es` | 2 | form 0 for n = 1, form 1 for every other n |
| `fr`, `pt_BR` | 2 | form 0 for n = 0 and n = 1, form 1 for every other n |
| `ja`, `zh_CN` | 1 | form 0 for every n |

These are the rules that the catalogs of RMT 3.2.0 have in their header
line `Plural-Forms`. rmt-cli uses this table. It does not read that
line.

The messages with a number are these seven. Every other message has
one text for every number:

| msgid | msgid_plural | The number |
|---|---|---|
| `%{count} file` | `%{count} files` | the number of files |
| `%{db_entries} database entry` | `%{db_entries} database entries` | the number of DownloadedFile rows |
| `Found product by target %{target}: %{products}.` | `Found products by target %{target}: %{products}.` | the number of found products |
| `Product %{products} could not be found and was not enabled.` | `Products %{products} could not be found and were not enabled.` | the number of targets that were not found |
| `Product %{products} could not be found and was not disabled.` | `Products %{products} could not be found and were not disabled.` | the number of targets that were not found |
| `Repository by ID %{repos} could not be found and was not enabled.` | `Repositories by IDs %{repos} could not be found and were not enabled.` | the number of ids that were not found |
| `Repository by ID %{repos} could not be found and was not disabled.` | `Repositories by IDs %{repos} could not be found and were not disabled.` | the number of ids that were not found |

Messages that are built in a special way. In this table, the entry
`x` is the entry with the msgid `x`. Its text is the result of
message-text for the message `x`:

| Where | How rmt-cli builds the text |
|---|---|
| help: the long description of a command | Each paragraph is a message. A paragraph that starts with `$ ` is no message. In a msgstr, a line break inside a paragraph counts as a space, and several spaces count as one. An empty line of a msgstr separates two paragraphs. |
| help: the line `Examples:` of a long description | For `products enable`, `products disable`, `products show`, `systems remove` and `systems purge`: the entry `Examples`, then `:`. For every other command: the entry `Examples:`. |
| help: the long description of `clean packages` | One entry has the three paragraphs. Its msgid starts with `Clean dangling package files based on current repository metadata.` It has line breaks inside its second paragraph, and it ends with a line break. |
| help: the line `# Default: <value>` | `# `, then the message `Default: <value>` |
| systems-purge: the question of step 3 | the message `Do you want to delete all the matching systems that contacted this RMT before <date>?`, then ` (`, the entry `y`, `/`, the entry `n` and `) ` |
| systems-purge: `Please answer y/n` | the entry `Please answer`, a space, the entry `y`, `/` and the entry `n` |
| systems-purge: `<failure>` | two placeholders with a space between them: `%{error_class}` for the kind of the failure and `%{message}` for its text |
| systems-purge: the message of step 7 | one of two entries, `Purged all systems that have not contacted this RMT since %{before}.` and the same text with `some` |
| repos-clean and clean-packages: `Only 'yes' will be accepted.` | the entry `Only '%{input}' will be accepted.` In repos-clean the value is the fixed text `yes`. In clean-packages it is the text of the entry `yes`. |
| clean-packages: `, hardlink` | `, `, then the entry `hardlink`. It is the value of `%{hardlink}`. For a file that is no hard link the value is empty. |
| download-files: the block of request_error | The first line is the entry `Request error:`. Each other line is two spaces, an entry, `: ` and the value. The entries are `Request URL`, `Response HTTP status code`, `Response body`, `Response headers`, `curl return code` and `curl return message`. |
| report-failure: the message of request_failed | One entry has the five lines and the placeholder of the body. Its msgid starts with `SCC API request failed. Error details:`. |

The headings of a table and of CSV output are messages. So are the
words that a table shows for true and false, such as `Mirror` and
`Don't Mirror`.

These parts of the output are no messages. They are the same in every
language:

- the usage of a command, the names of commands and options, and the
  default value of an option
- names, descriptions and other values from the database and from SCC
- a number, a human size, a shown time and a date
- the names of the TransferResult values
- the level names of the log, and the form of a log line
- the lines with RIGHT-ARROW, LEFT-ARROW and DOWN-ARROW, and the start
  of a line with TIMES
- the values `true` and `false` in CSV output
- the files that rmt-cli writes

The text of a failure can come from the operating system, from the
database, from a library or from `gpg`. Such a text is no message of
this specification, and its language is not defined.

What rmt-cli reads is the same in every language, with two exceptions.
The exceptions are the answers of systems-purge and of clean-packages.
The forms of `--before` have the English names of the months in every
language.

rmt-cli writes every text in UTF-8, also when the value of `LANG` names
another character set. RMT 3.2.0 does the same.

Messages without an entry. These messages have no entry in a catalog
file, so they are in English in every language. Every other message of
this specification has an entry in each of the six languages:

| Message | Behavior |
|---|---|
| `Successfully removed <n> obsolete repositories` | sync |
| `Removed repositories [<scc ids>] from '<friendly name>'` | store-scc-data |
| the four log lines of step 4 of mirror-one-repository | mirror-one-repository |
| `Parsing '<path> (<size>MB)'` | mirror-repomd |
| `Extracting package list from metadata file <path>` | mirror-debian |
| `No license directory found for repository '<url>'` | mirror-licenses |
| `HTTP HEAD request for: <url>`, `HTTP request for: <url>`, `  (cached mtime matches server last modified: <time>)`, `  (new mtime: <time>)`, `Server did not provide 'Last-Modified' header, using current time` | download-files |
| `Spec-SHA256: ` and the checksum | version |
| `beta, released`, the description of the option `--release-stage` | parse-command-line |

All of them except the last are written only with the log level debug
or with the option `--debug`.

Entries that rmt-cli does not use. The file `rmt.po` of a language has
306 entries. rmt-cli uses 264 of them. The other 42 are for messages of
the API of rmt-server, for the program `rmt-data-import`, and for
messages that RMT 3.2.0 does not write. rmt-server writes its messages
in English. Each line of the block below is the msgid of one of the 42,
as the catalog files have it between the double quotes:

```
Required parameters are missing or empty: %s
Unknown Registration Code.
Not yet activated Registration Code. Visit https://scc.suse.com to activate it.
The requested product '%s' is not activated on this system.
No repositories found for product: %s
Not all mandatory repositories are mirrored for product %s. Missing Repositories (by ids): %s. On the RMT server, the missing repositories can be enabled with: rmt-cli repos enable %s;  rmt-cli mirror
No subscription found with this registration code
The subscription with the provided Registration Code is expired
The subscription with the provided Registration Code does not include the requested product '%s'
The product you are attempting to activate (%{product}) requires one of these products to be activated first: %{required_bases}
The product you are attempting to activate (%{product}) is not available on your system's base product (%{system_base}). %{product} is available on %{required_bases}.
Uptime data is malformed '%s'
Updated system information for host '%s'
No product found on RMT for: %s
The product \"%s\" is a base product and cannot be deactivated
Cannot deactivate the product \"%s\". Other activated products depend upon it.
%s is not yet activated on the system.
Could not find system with login \\\"%{login}\\\" and password \\\"%{password}\\\"
Invalid system credentials
System with login \\\"%{login}\\\" authenticated without token header
System with login \\\"%{login}\\\" authenticated with token \\\"%{system_token}\\\"
System with login \\\"%{login}\\\" (ID %{new_id}) authenticated and duplicated from ID %{base_id} due to token mismatch
Requested service not found
The requested products '%s' are not activated on the system.
Multiple base products found: '%s'.
No base product found.
There are activated extensions/modules on this system that cannot be migrated. \nDeactivate them first, and then try migrating again. \nThe product(s) are '%s'. \nYou can deactivate them with \n%s
Enabled mirroring for repository %{repo}
Repository %{repo} was not found in RMT database, perhaps you no longer have a valid subscription for it
Added association between %{repo} and product %{product}
Product %{product} not found!\nTried to attach custom repository %{repo} to product %{product},\nbut that product was not found. Attach it to a different product\nby running '%{command}'\n
Duplicate entry for system %{system}, skipping
Failed to import system %{system}
Hardware information stored for system %{system}
Path to unpacked SMT data tarball
Do not import the systems that were registered to the SMT
Do not import system hardware info from MachineData table
RMT has not been synced to SCC yet. Please run '%{command}' before
importing data from SMT.
Do you want to delete these systems?
Try to access non existing temporary directory %{name}
SCC credentials not set.
```

rmt-cli uses every entry of the files `rmt-additions.po`.

POSTCONDITIONS:
- with the language `en`, the result is the English text of this
  specification
- no catalog file ends a run with an error
- rmt-cli does not change a catalog file

ERRORS:
- none. A catalog file or an entry that rmt-cli cannot use gives the
  English text.

## BEHAVIOR/INTERNAL: write-log
Constraint: required

The log of rmt-cli. The log goes to standard output.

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
1. The log level is debug with the option `--debug`, and when
   `log_level.cli` of the Configuration is `debug`. In every other case
   it is info.
2. Leave out a message with a level below the log level.
3. When the environment variable `LOG_TO_JOURNALD` has a value that is
   not empty, the journal format is used:
   a. Before the first line of the run, write
      `<6>INFO: RMT version <Version>` and a line break.
   b. Write `<N>LEVEL: message` and a line break. LEVEL is the level in
      capital letters. N is 7 for debug, 6 for info, 4 for warn, 3 for
      error and 2 for fatal.
4. In every other case, write
   `L, [YYYY-MM-DDTHH:MM:SS.ffffff #PID] LEVEL -- : message` and a line
   break. L is the first letter of LEVEL. The time is the local time
   with six digits for the fraction of the second. PID is the number of
   the process. LEVEL is as wide as five characters, with spaces in
   front of a shorter one.

Example of step 4: `I, [2026-12-25T10:00:00.123456 #4711]  INFO -- : Mirroring complete.`

POSTCONDITIONS:
- rmt-cli writes no log file
- no line has the SCC password or the token of a repository

ERRORS:
- none

## BEHAVIOR/INTERNAL: render-table
Constraint: required

Writes rows as a table with borders.

INPUTS:
```
headings: list of string
rows:     list of list of string
```

OUTPUTS:
```
lines on standard output
```

PRECONDITIONS:
- at least one row

STEPS:
1. A cell can have several lines. The width of a column is the greatest
   display width of a line in its heading and its cells. Display width
   is a term of TYPES.
2. A border line starts and ends with `+`, and it has `+` between the
   columns. A column has as many `-` as its width plus 2.
3. A text line starts and ends with `|`, and it has `|` between the
   columns. A column has one space, the text, spaces up to the width of
   the column, and one space. The text and these spaces together have
   the display width of the column.
4. Write a border line, the text line of the headings, and a border
   line.
5. For each row, write one text line per line of its longest cell. A
   cell with fewer lines is empty in the other lines.
6. Write a border line.

A value that is none is the empty text. A number is written with its
digits.

POSTCONDITIONS:
- every line of the table has the same display width

ERRORS:
- none

## BEHAVIOR/INTERNAL: render-csv
Constraint: required

Writes rows as comma-separated values.

INPUTS:
```
headings: list of string
rows:     list of list of string
```

OUTPUTS:
```
lines on standard output
```

PRECONDITIONS:
- none

STEPS:
1. Write one line for the headings and one line per row. A line has its
   fields with `,` between them, and a line break at the end.
2. A value that is none is an empty field. The empty text is the field
   `""`.
3. A field that has a `,`, a `"` or a line break is put between two
   `"`, and every `"` in it is written twice.

POSTCONDITIONS:
- the headings are written also without a row

ERRORS:
- none

## BEHAVIOR/INTERNAL: find-products
Constraint: required

Finds the products that a target names. A target is a product id or a
product string.

INPUTS:
```
target: string
```

OUTPUTS:
```
list of Product, with at least one entry
```

PRECONDITIONS:
- start-up ended without an error

STEPS:
1. If the target is a whole number, find the Product with that id; if
   there is none → no_such_id.
2. In every other case, split the target at `/` into identifier,
   version and arch. Find the products with the identifier and the
   version. With an arch, they have that arch too. A target without a
   version finds the products without a version.
3. If step 2 finds no Product → no_such_target.

POSTCONDITIONS:
- a target with an arch finds at most one Product per identifier and
  version

ERRORS:
- no_such_id: `Product by ID <target> not found.`
- no_such_target: `No product found for target <target>.`

## BEHAVIOR/INTERNAL: find-repository
Constraint: required

Finds the Repository that an id of the command line names.

INPUTS:
```
id:     string
custom: boolean                 // true: only a custom repository counts
```

OUTPUTS:
```
Repository
```

PRECONDITIONS:
- start-up ended without an error

STEPS:
1. With `custom`, and when the id is a whole number: find the
   Repository whose row id is that number.
2. Without a Repository from step 1, find the Repository whose
   friendly_id is the id.
3. If there is no Repository → not_found.
4. With `custom`, if the Repository is not a custom repository →
   not_found.

POSTCONDITIONS:
- the commands of `repos custom` never change an SCC repository

ERRORS:
- not_found: `Repository by ID <id> not found.`

## BEHAVIOR/INTERNAL: scc-request
Constraint: required

One request to the API of SCC, and the reading of a list that SCC sends
in pages.

INPUTS:
```
method: GET | PUT | DELETE
path:   string                  // for example /organizations/products
body:   JSON text or none
```

OUTPUTS:
```
the JSON value of the answer; for a list, the entries of all pages
```

PRECONDITIONS:
- `scc.username` and `scc.password` of the Configuration have values

STEPS:
1. The base is `scc.host` of the Configuration. Its default is
   `https://scc.suse.com/connect`. If it is no URL with the scheme http
   or https → bad_host.
2. Send the request to the base followed by the path, with
   HttpClient.Send. It has HTTP Basic credentials with `scc.username`
   and `scc.password`, and these headers:
   a. `Accept: application/vnd.scc.suse.com.v4+json`
   b. `Content-Type: application/json`
   c. `RMT: <the system UUID>`
   d. `HOST-SYSTEM: <the host login of start-up>`
3. The system UUID is the content of the file
   `/var/lib/rmt/system_uuid`, without white space at its ends. When
   the file is absent or empty, rmt-cli writes a new UUID from
   RandomSource.NewUuid into it first.
4. With `http_client.verbose` true, log `Request to: <url>` before the
   request and `Response: <body>` after it, level info.
5. If the status is 401 → scc_credentials.
6. If the status is not from 200 to 299, or no answer arrived →
   request_failed.
7. For a GET of a list: send the query `page=1`. The answer is a JSON
   list. While the header `Link` of the answer has an entry with
   `rel="next"`, send the request again with the next page number. The
   result has the entries of all pages, in their order.

POSTCONDITIONS:
- rmt-cli sends the SCC credentials to the host of `scc.host` only

ERRORS:
- bad_host: the log line
  `Encountered an error validating <host>. Be sure to add http/https if it's an absolute url, i.e IP Address`,
  level error. Exit code 1.
- scc_credentials: see report-failure. Exit code 3.
- request_failed: see report-failure. Exit code 1.

## BEHAVIOR/INTERNAL: store-scc-data
Constraint: required

Stores the products, repositories and subscriptions of SCC in the
database. `sync` and `import data` use it.

INPUTS:
```
products:      list of SccProduct
repositories:  list of SccRepository
subscriptions: list of SccSubscription
```

OUTPUTS:
```
changed tables
```

PRECONDITIONS:
- the caller has the command lock (see run-locked)

STEPS:
1. The product steps. Log `Updating products`, level info. For each
   SccProduct of the list, do the steps 2 to 8 in one transaction for
   the product and all products below it. It is the root product.
2. Log `Adding/Updating product <identifier>/<version>/<arch>`, level
   debug. Without an arch, the text ends after the version.
3. Find the Product with the id, or create it. Set the fields of
   Product that the SccProduct has. If the product_class has the text
   `RANCHER`, set the arch to `unknown`, and log
   ``Setting architecture for <product string> to `unknown` ``, level
   debug.
4. Find the Service of the Product, or create it. A new Service gets
   the id of the Product, unless another Service has that id.
5. For each SccRepository of the SccProduct:
   a. Delete every other Repository that has the url as external_url.
   b. Find the Repository with the id as scc_id, or create it.
   c. Set name, description, enabled, autorefresh and
      installer_updates from the SccRepository. Set scc_id to the id,
      friendly_id to the id as text, external_url to the url, and
      local_path to the local path of the url.
   d. Create the RepositoryService row for it and the Service, unless
      it exists.
6. Delete the RepositoryService rows of the Service for SCC
   repositories that the SccProduct does not have. When there is one,
   log `Removed repositories [<scc ids>] from '<friendly name>'`, level
   debug.
7. For the root product, delete every ProductExtension row that has it
   as root product. For a product below the root, create a
   ProductExtension row, unless it exists. The row has the product
   above it, this product as extension, and the root product. It has
   `recommended` and `migration_extra` of the SccProduct.
8. Do the steps 2 to 8 for each entry of `extensions` of the
   SccProduct.
9. After all products: for each SccProduct, also below the roots,
   delete the ProductPredecessor rows of the Product. Create one row of
   the kind online per id of `online_predecessor_ids`, and one of the
   kind offline per id of `offline_predecessor_ids`. An id without a
   Product gets no row.
10. The repository steps. Log `Updating repositories`, level info. For
    each SccRepository of the list, find the Repository with the id as
    scc_id; if there is none → unknown_scc_repository. Set enabled and
    autorefresh. Set auth_token to the query of the url. Set
    external_url to the scheme, the host and the path of the url. Set
    local_path to the local path of the url.
11. The subscription steps. Log `Updating subscriptions`, level info.
    For each SccSubscription, find the Subscription with the id, or
    create it. Set the fields of Subscription that the SccSubscription
    has, with `type` as kind. Create a SubscriptionProductClass row for
    each of its product classes, unless it exists.

If the database fails in a step → a DatabaseFailure, as report-failure
says.

POSTCONDITIONS:
- the repository lists of the products do not give the token of a
  repository. Only step 10 sets auth_token.
- `mirroring_enabled` and `last_mirrored_at` of a Repository are never
  set by these steps. A new Repository has mirroring_enabled false.
- a Subscription that SCC does not send any more stays in the database

ERRORS:
- unknown_scc_repository: `SCC repository <id> is not in the database.`
  Exit code 1.

## BEHAVIOR/INTERNAL: mirror-repositories
Constraint: required

Mirrors a list of repositories and collects the errors. The three
`mirror` commands use it.

INPUTS:
```
repositories:             list of Repository
revalidate:               boolean or none
verify_checksums:         boolean or none
do_not_raise_unpublished: boolean
```

OUTPUTS:
```
TransferCount, added to the counts of the run
entries in the mirror errors of the run
```

PRECONDITIONS:
- the caller has the command lock, except for step 1

STEPS:
1. The option check, before the lock:
   a. If `verify_checksums` is true and `revalidate` is false →
      option_conflict.
   b. Checksum verification is on when `verify_checksums` is true, or
      when it is not set and `mirroring.verify_checksums` is true.
   c. With checksum verification on, log
      `Package checksum verification enabled: computing cryptographic hashes for all local packages. This will increase disk I/O.`,
      level info.
2. For each Repository of the list:
   a. If its mirroring_enabled is false, add
      `Mirroring of repository with ID <friendly_id> is not enabled` to
      the mirror errors and go on.
   b. If it is a redirected repository, log
      `Skipping mirroring of redirected repository: <name>`, level
      info, and go on.
   c. Run mirror-one-repository. The MirrorRun has the mirror directory
      as base_dir, airgapped false, mirror_sources from
      `mirroring.mirror_src`, and `verify_checksums` as given.
      `revalidate` is true with checksum verification on, and as given
      in every other case.
   d. On success, set last_mirrored_at of the Repository to Now() and
      add the TransferCount to the counts.
   e. If it fails with hardlink_failed → hardlink_failed.
   f. On another failure, add
      `Repository '<name>' (<friendly_id>): <message>` to the mirror
      errors. With `do_not_raise_unpublished`, remember the Repository
      as failed.

POSTCONDITIONS:
- a failure of one Repository does not stop the mirroring of the others

ERRORS:
- option_conflict: `Cannot combine --no-revalidate with --verify-checksums because checksum verification requires repodata revalidation.`
  Exit code 1.
- hardlink_failed: see report-failure. It ends the command.

## BEHAVIOR/INTERNAL: finish-mirroring
Constraint: required

Writes the summary of a `mirror` command and decides its exit code.

INPUTS:
```
repositories:             integer      // the number that the command gives
counts:                   TransferCount
start:                    Timestamp
errors:                   list of string   // the mirror errors
do_not_raise_unpublished: boolean
```

OUTPUTS:
```
log lines
```

PRECONDITIONS:
- the mirroring of the command ended

STEPS:
1. Without a mirror error, log these lines, level info, each between
   `ESC[32m` and `ESC[0m`. Then end.
   a. `Total mirrored repositories: <n>`
   b. `Total transferred files: <n>`
   c. `Total transferred file size: <human size>`
   d. `Total Mirror Time: <HH:MM:SS>`, the time since the start
   e. `Mirroring complete.`
2. With mirror errors, log
   `The following errors occurred while mirroring:` and then each
   error, level warn, each between `ESC[31m` and `ESC[0m`. An error
   that does not end with `.` gets one.
3. Log `Mirroring completed with errors.`, level warn, between
   `ESC[33m` and `ESC[0m`.
4. If `do_not_raise_unpublished` is not set → mirror_errors.
5. The products of the failure are the products with the ids of the
   failed products that mirror-product remembered. When it remembered
   none, they are the products of the repositories that
   mirror-repositories remembered as failed.
6. If there is no such product → mirror_errors.
7. If one of these products has the product_type base and a
   release_stage other than `alpha` and `beta` → mirror_errors.
8. If one of the other products has a root product with the
   product_type base and a release_stage other than `alpha` and `beta`
   → mirror_errors.
9. End without an error.

POSTCONDITIONS:
- without `--do-not-raise-unpublished`, a mirror error always gives the
  exit code 1

ERRORS:
- mirror_errors: `The command exited with errors.` Exit code 1.

## BEHAVIOR/INTERNAL: mirror-one-repository
Constraint: required

Mirrors one Repository from its source into a directory.

INPUTS:
```
repository: Repository
source:     string              // the external_url, or a file URL for import repos
run:        MirrorRun
```

OUTPUTS:
```
TransferCount
```

PRECONDITIONS:
- the user of the process can write to `run.base_dir`

STEPS:
1. Find the type of the repository. Look for the file
   `repodata/repomd.xml` below the source, and then for the file
   `Release`. The first that is there decides: repomd or Debian.
   a. For a file URL, the file is there when it exists.
   b. For another URL, send a HEAD request that follows redirects, with
      the auth_token of the Repository as query. A status from 200 to
      299 means that the file is there.
   c. If the request ends with operation_timedout → timed_out.
   d. If no answer arrives for another reason → no_connection.
   e. If the status is 403 → access_denied.
   f. If neither file is there → unknown_type.
2. The target directory is `run.base_dir` followed by the local_path of
   the Repository. Log `Mirroring repository <name> to <directory>`,
   level info.
3. Run mirror-repomd or mirror-debian; on failure → mirror_failed, with
   the message of that failure.
4. After step 3, also after a failure, clean the target directory. All
   log lines of this step have the level debug.
   a. Remove the directories for temporary files that the run made.
   b. Log `Removing stale metadata files...`.
   c. Remove the directory `repodata/repodata`, if it is there, and log
      ``Removing broken repodata/repodata directory from `<directory>` ``.
   d. Remove every entry whose name starts with `.old_`, and log
      ``Removing old metadata backup directory `<path>` `` for each.
   e. A failure of this step is logged as
      `Can not remove stale metadata directory: <error>` and changes
      nothing else.

POSTCONDITIONS:
- after a failure, the target directory has the metadata that it had
  before the run. Package files that the run downloaded stay.
- the Repository row is not changed. The callers set last_mirrored_at.

ERRORS:
- timed_out: `Request timed out`
- no_connection: `Failed to connect: <text of the failure>`
- access_denied: `Access denied, please check your subscriptions`
- unknown_type: `Unknown repository type`
- mirror_failed: `Error while mirroring repository: <message>`
- hardlink_failed of check-local-file, from mirror-debian

## BEHAVIOR/INTERNAL: mirror-repomd
Constraint: required

Mirrors a repository in the repomd format, the format of RPM
repositories.

INPUTS:
```
repository: Repository
source:     string
run:        MirrorRun
```

OUTPUTS:
```
TransferCount
```

PRECONDITIONS:
- mirror-one-repository found the type repomd

STEPS:
1. Create the target directory; on failure → no_directory.
2. Create the directory `.tmp_metadata` in it; on failure →
   no_temp_directory.
3. If the source ends with `product/`, run mirror-licenses; on failure
   → the error of mirror-licenses.
4. Log `Mirroring metadata files`, level debug. Download
   `repodata/repomd.xml` into the temporary directory with
   download-files. The target directory is its cache directory.
5. Download `repodata/repomd.xml.asc` and `repodata/repomd.xml.key` the
   same way.
   a. If one of them has the status 404, log
      `Repository metadata signatures are missing`, level info, and go
      on with step 6.
   b. On another failure of the download → signature_download.
   c. Run verify-signature; on failure → the error of verify-signature.
6. Revalidation is on with checksum verification on. In every other
   case `run.revalidate` decides, and `mirroring.revalidate_repodata`
   when it is not set. Log
   `Repodata revalidation enabled: checking all repodata files` or
   `Repodata revalidation disabled: checking only updated repodata files`,
   level debug.
7. Read `repomd.xml`. Each element `data` names one metadata file. Its
   attribute `type` has the type. Its elements `location`, `checksum`
   and `size` have the path, the checksum with its type, and the size.
8. A metadata file is new in three cases: the target directory does not
   have it, it has no checksum type, or the file in the target
   directory has another checksum. Download the new files into the
   temporary directory. Copy the others from the target directory into
   it.
9. The metadata files to read are the new ones. With revalidation on,
   they are all metadata files.
10. Log `Extracting package list from metadata`, level debug. Read the
    files to read of the type primary. With `mirroring.mirror_drpm`
    true, read those of the type deltainfo too. Log
    `Parsing '<path> (<size>MB)'` for each, level debug, with the size
    in units of 1048576 bytes and one digit after the point.
11. A primary file names one package per element `package`. The
    elements `location`, `arch` and `checksum` have its path, its
    architecture and its checksum. The attribute `package` of the
    element `size` has its size. A deltainfo file names one file per
    element `delta`. The elements `filename`, `checksum` and `size` have
    its path, its checksum and its size. Its architecture is that of
    the element `newpackage` around it.
12. Log `Mirroring new packages`, level debug. For each named file, run
    check-local-file. A file whose path ends with `.drpm` is left out
    when `mirroring.mirror_drpm` is false.
13. Download the files that check-local-file asks for, with
    download-files. A failed file does not stop the others. If files
    failed → files_failed.
14. Remove the content of `repodata` in the target directory, and move
    the content of `repodata` of the temporary directory there; on
    failure → move_failed.

A metadata file whose name ends with `.gz`, `.bz2`, `.xz` or `.zst` is
compressed with gzip, bzip2, xz or zstd.

A failure in the steps 4 to 9 has the text
`Error while mirroring metadata: <error>`. A failure in the steps 10 to
13 has the text `Error while mirroring packages: <error>`. This includes
hardlink_failed of check-local-file, with `<source> RIGHT-ARROW <target>`
as `<error>`.

POSTCONDITIONS:
- the metadata of the target directory changes in step 14 only, after
  every package is there
- a package file that the new metadata does not name is not removed.
  `clean packages` removes it later.

ERRORS:
- no_directory: `Could not create local directory <directory> with error: <error>`
- no_temp_directory: `Could not create a temporary directory: <error>`
- signature_download: `Error while mirroring metadata: Downloading repo signature/key failed with: <message>, HTTP code <status>`
- files_failed: `Error while mirroring packages: Failed to download <n> files`
- move_failed: `Error while moving files <source> to <target>: <error>`
- every error of mirror-licenses, verify-signature and download-files,
  with the text above in front

## BEHAVIOR/INTERNAL: mirror-debian
Constraint: required

Mirrors a repository in the Debian format.

INPUTS:
```
repository: Repository
source:     string
run:        MirrorRun
```

OUTPUTS:
```
TransferCount
```

PRECONDITIONS:
- mirror-one-repository found the type Debian

STEPS:
1. Create the target directory and the directory `.tmp_metadata` in it;
   on failure → no_directory or no_temp_directory, as in mirror-repomd.
2. Log `Mirroring metadata files`, level debug. Download `Release` into
   the temporary directory with download-files. The target directory is
   its cache directory.
3. Check the signature as in step 5 of mirror-repomd, with the files
   `Release.gpg` and `Release.key`; on failure → bad_signature.
4. Read `Release`. After the line `SHA256:`, every line with one space,
   64 hexadecimal digits, a size and a path names one metadata file
   with its SHA256 checksum.
5. Download the metadata files whose name has `Packages.gz` or
   `Packages.xz` into the temporary directory; on failure → the error
   of download-files.
6. Download the other metadata files and the file `InRelease`. A failed
   file is left out.
7. With revalidation on, as in step 6 of mirror-repomd, the files to
   read are all metadata files. In every other case they are the new
   ones, as in step 8 of mirror-repomd. Log
   `Debian metadata revalidation enabled: checking all metadata files`
   or
   `Debian metadata revalidation disabled: checking only updated metadata files`,
   level debug.
8. For each file to read whose name has `Packages.gz` or `Packages.xz`:
   log `Extracting package list from metadata file <path>`, level
   debug. Uncompress it; on failure → unreadable_list. It has blocks of
   lines with an empty line after each block. A line is a name, `: `
   and a value. A block names one package: its path in `Filename`, its
   architecture in `Architecture`, its SHA256 checksum in `SHA256`, and
   its size in `Size`.
9. The path of a package is below the source. When the source has
   `/dists/` in its path and ends with `/`, the path is below the part
   of the source before `dists/`. The same applies to the target
   directory.
10. For each package, run check-local-file; on failure →
    hardlink_failed. Log `Mirroring packages`, level debug. Download the
    files that it asks for; on failure → the error of download-files.
11. Move the content of the temporary directory into the target
    directory; on failure → move_failed.

POSTCONDITIONS:
- the files `Release`, `Release.gpg`, `Release.key` and `InRelease` of
  the target directory change in step 11 only

ERRORS:
- no_directory, no_temp_directory, move_failed: as in mirror-repomd
- bad_signature: `Error while mirroring metadata: <error>`, with the
  error of verify-signature, or with
  `Downloading repo signature/key failed with: <message>, HTTP code <status>`
- unreadable_list: `Could not read '<file>': <error>`
- hardlink_failed: see report-failure. It ends the command.
- every error of download-files

## BEHAVIOR/INTERNAL: mirror-licenses
Constraint: required

Mirrors the license files of a product repository. They are beside the
repository, in a directory whose name is the name of the repository
directory with `.license` at its end.

INPUTS:
```
repository: Repository
source:     string
run:        MirrorRun
```

OUTPUTS:
```
files in the license directory
```

PRECONDITIONS:
- the source ends with `product/`

STEPS:
1. The license source is the source without the `/` at its end,
   followed by `.license/`. The license directory is made the same way
   from the target directory. Log
   `Mirroring repository <name> to <license directory>`, level info.
2. Send a HEAD request for `directory.yast` below the license source,
   as in step 1 of mirror-one-repository. If the status is not from 200
   to 299, log `No license directory found for repository '<url>'`,
   level debug, with the URL without the token, and end.
3. Create the directory `.tmp_license` in the license directory; on
   failure → no_temp_directory.
4. Download `directory.yast` into it with download-files. The license
   directory is its cache directory. On failure → license_failed.
5. Each line of `directory.yast`, without white space at its ends,
   names one file. The line `directory.yast` is left out. Download
   these files; on failure → license_failed.
6. Move the content of the temporary directory into the license
   directory; on failure → move_failed.
7. Remove the temporary directory, also after a failure.

POSTCONDITIONS:
- a repository without a license directory is not an error

ERRORS:
- no_temp_directory, move_failed: as in mirror-repomd, with
  `Error while mirroring repository: ` in front
- license_failed: `Error while mirroring repository: Error while mirroring license files: <error>`

## BEHAVIOR/INTERNAL: mirror-product-tree
Constraint: required

Gets the file `product_tree.json`. SUSE Manager reads it from RMT.

INPUTS:
```
base_dir: string
source:   string or none        // a file URL for import repos
```

OUTPUTS:
```
the file suma/product_tree.json
```

PRECONDITIONS:
- none

STEPS:
1. The target is the directory `suma` in `base_dir`. When `base_dir` is
   the mirror directory, the target is the directory `suma` beside the
   mirror directory: `/usr/share/rmt/public/suma`.
2. Without a source, the source is `https://scc.suse.com/suma/`. When
   `scc.host` of the Configuration has a value, the source is that URL
   with the path `/suma/`.
3. Log `Mirroring SUSE Manager product tree to <target>/`, level info.
4. Download `product_tree.json` from the source into the target with
   download-files, without a cache directory; on failure → tree_failed.

POSTCONDITIONS:
- the file is not recorded as a DownloadedFile

ERRORS:
- tree_failed: `Could not mirror SUSE Manager product tree with error: <message>`

## BEHAVIOR/INTERNAL: download-files
Constraint: required

Downloads a list of files. It reuses an older copy when the server says
that the file did not change.

INPUTS:
```
files:          list of FileReference
continue:       boolean         // true: a failed file does not stop the others
auth_token:     string or none  // the auth_token of the Repository
record:         boolean         // false for airgapped runs and for the product tree
```

OUTPUTS:
```
TransferCount
the failed files, with `continue`
```

PRECONDITIONS:
- none

STEPS:
1. The URL of a file is its relative_path, resolved against its
   base_url. In the name after the last `/`, every character other than
   a letter, a digit, `-`, `_`, `.` and `~` is percent-encoded. For a
   URL that is no file URL, the auth_token is the query.
2. The cache step, for every file with a cache directory that has the
   file, and with an http or https URL:
   a. Log `HTTP HEAD request for: <url>`, level debug. Send a HEAD
      request that follows redirects. Up to 4 requests run at the same
      time.
   b. If the request fails, log
      `Poking <path> failed with <TransferResult> (<status>). Retrying <n> more times after 2 seconds`,
      level warn, wait 2 seconds, and send it again. `<n>` goes from 4
      down to 1.
   c. If it still fails → request_error. With `continue`, the file is a
      failed file in place of the error.
   d. If the header `Last-Modified` of the answer gives the
      modification time of the cached file, the cached file is used.
      Copy it to the local path of the file, with its times. Log
      `RIGHT-ARROW <file name>`, level info, and
      `  (cached mtime matches server last modified: <time>)`, level
      debug. The file is done.
3. Download every other file. Up to 4 downloads run at the same time.
   For each file:
   a. Create the directory of its local path.
   b. For a file URL whose file does not exist → file_missing. It
      counts as the status 404.
   c. Log `HTTP request for: <url>`, level debug. Send a GET request
      that follows redirects. Write the body to a temporary file.
   d. If the status is not 200, or the transfer did not end with ok →
      request_error. A file URL has no status.
   e. If the file has a checksum and a checksum type, compute the
      checksum of the temporary file. If the type is unknown →
      unknown_hash. If the checksums differ → checksum_mismatch.
   f. Move the temporary file to the local path and give it the mode
      0644. Set its modification time to the time of the header
      `Last-Modified`. Without that header, log
      `Server did not provide 'Last-Modified' header, using current time`,
      level debug.
   g. When `record` is set and the local path ends with `.rpm` or
      `.drpm`, write the DownloadedFile row for the local path. The row
      has the checksum, the checksum type and the size.
   h. Add 1 and the size to the TransferCount. Log
      `DOWN-ARROW <file name>`, level info, and
      `  (new mtime: <time>)`, level debug.
4. When a download fails with an error of step 3:
   a. If the status is not 404 and the file was tried fewer than 5
      times: log
      `Downloading <url> failed with <message>. Retrying <n> more times after 2 seconds`,
      level warn, wait 2 seconds, and try again. `<n>` goes from 4 down
      to 1.
   b. In every other case, with `continue`: log
      `TIMES <file name> - <message>`, level warn. The file is a failed
      file, and the other downloads go on.
   c. Without `continue`: stop all downloads → the error.

The checksum types are MD5, SHA1, SHA256, SHA384 and SHA512. The name of
a type is compared without regard to case and to characters other than
letters and digits. `SHA` means SHA1.

For request_error, rmt-cli first logs the block below, level debug:

```
Request error:
  Request URL: <effective url>
  Response HTTP status code: <status>
  Response body: <body>
  Response headers: <headers, joined with "; ">
  curl return code: <TransferResult>
  curl return message: <text of the failure>
```

An empty value of this block is written as `''`.

POSTCONDITIONS:
- a local path never has a file that is half written, or whose checksum
  is wrong
- the URLs in the log have no token

ERRORS:
- file_missing: `<url> - File does not exist`
- request_error: `<url> - request failed with HTTP status code <status>, return code '<TransferResult>'`
- unknown_hash: `Unknown hash function <type>`
- checksum_mismatch: `Checksum doesn't match`

## BEHAVIOR/INTERNAL: check-local-file
Constraint: required

Decides whether a package file must be downloaded. It can use a file
that is there already, at the same place or at another one.

INPUTS:
```
file: FileReference
run:  MirrorRun
```

OUTPUTS:
```
download | no download
```

PRECONDITIONS:
- the file has a checksum, a checksum type and a size

STEPS:
1. If the arch of the file is `src` and `run.mirror_sources` is false,
   the result is no download.
2. A file on disk is valid when it exists and has the expected size.
   With checksum verification on, its checksum must be right too.
3. If the local path of the file is valid, write the DownloadedFile row
   for the local path. The row has the checksum, the checksum type and
   the size. The result is no download.
4. In every other case, remove the local path if it is there, and
   delete the DownloadedFile rows with the local path.
5. Take the DownloadedFile rows with the checksum and the checksum type
   of the file, in the order of their ids. For each row whose file is
   not valid, remove that file and delete the row.
6. If no row is left, the result is download.
7. Create the directory of the local path. With dedup_method hardlink
   and `run.airgapped` false, make the local path a hard link to the
   file of the first row; on failure → hardlink_failed. Log
   `LEFT-ARROW <file name>`, level info.
8. In every other case, copy the file of the first row to the local
   path. Log `RIGHT-ARROW <file name>`, level info.
9. With `run.airgapped` false, write the DownloadedFile row for the
   local path. The result is no download.

Checksum verification is on when `run.verify_checksums` is true, or
when it is not set and `mirroring.verify_checksums` is true.

POSTCONDITIONS:
- a file that is used again has the expected size. With checksum
  verification on, it has the expected checksum.
- a DownloadedFile row never names a file that this behavior found to
  be absent or wrong

ERRORS:
- hardlink_failed: see report-failure

## BEHAVIOR/INTERNAL: verify-signature
Constraint: required

Checks the signature of a metadata file with the key that the repository
gives.

INPUTS:
```
signed file, signature file, key file: paths
```

OUTPUTS:
```
valid
```

PRECONDITIONS:
- the three files exist

STEPS:
1. Create a new directory for temporary files, as the home directory of
   the SignatureTool, with the keyring `keyring` in it.
2. Call SignatureTool.ImportKey with the key file. If the exit code is
   not 0, log `GPG command failed with <exit code>: <command>` and
   `GPG output: <output>`, level warn → import_failed.
3. Call SignatureTool.Verify with the signature file and the signed
   file. If the exit code is not 0, log `GPG command: <command>` and
   `GPG output: <output>`, level warn → bad_signature.
4. Remove the directory, also after a failure.

POSTCONDITIONS:
- the keyrings of the user and of the host are not used and not changed
- the check proves that the key of the repository signed the file. It
  does not prove who owns the key, because the key comes from the same
  place as the file.

ERRORS:
- import_failed: `GPG key import failed`
- bad_signature: `GPG signature verification failed`

## BEHAVIOR/INTERNAL: delete-system
Constraint: required

Removes one System with everything that belongs to it.

INPUTS:
```
system: System
```

OUTPUTS:
```
none
```

PRECONDITIONS:
- start-up ended without an error

STEPS:
1. In one transaction, delete the System, its Activation rows, its
   SystemUptime rows and its SystemProfile rows; on failure →
   delete_failed.
2. Delete every Profile that had a SystemProfile row of this System and
   that has no SystemProfile row now.
3. If scc_system_id of the System has a value, create a
   DeregisteredSystem with that value, unless one exists.

POSTCONDITIONS:
- `systems scc-sync` tells SCC about the removal later

ERRORS:
- delete_failed: the caller gives the message

## PRECONDITIONS

- The database exists and has the tables of this Version. rmt-server
  creates them with its command `database-setup`.
- The configuration file `/etc/rmt.conf` has the key `database`, and the
  user `_rmt` can read it. `sync`, `export data` and `systems scc-sync`
  need the SCC credentials of the organization in it.
- The user `_rmt` and the group `nginx` exist. The user `_rmt` can write
  to the mirror directory, to the directory `suma` beside it and to
  `/var/lib/rmt`.
- The host reaches SCC and the hosts of the repositories, directly or
  through the proxy of the Configuration. The two `import` commands and
  the commands that only read or change the database do not need this.
- The program `gpg` is installed.
- With MariaDB and PostgreSQL, the clocks of the host and of the
  database server show the same time.
- rmt-server uses the same engine and the same database as rmt-cli.

## POSTCONDITIONS

- rmt-cli ends with the exit code 0 when the command had no error. The
  other exit codes are 1, 2 and 3, as report-failure says.
- rmt-cli writes files below the mirror directory, below the directory
  `suma` beside it, and below the directory of an `export` command. It
  also writes the file `/var/lib/rmt/system_uuid`, and files in the
  directory for temporary files of the host. With SQLite 3 it writes the
  database file, the files that the engine keeps beside it, and the
  lock file. It writes nowhere else.
- rmt-cli changes these tables: products, products_extensions,
  product_predecessors, services, repositories, repositories_services,
  subscriptions, subscription_product_classes, downloaded_files and
  deregistered_systems. In the table systems it sets scc_system_id and
  scc_registered_at, and it deletes rows. It deletes the rows of
  activations, system_uptimes, system_profiles and profiles that belong
  to a deleted System.
- After a command that ended with an error, a later run of the same
  command can do the work again. No command needs a repair of the
  database or of the mirror directory by hand.

## INVARIANTS

- [observable] the exit code is 0, 1, 2 or 3; it is 2 only when the database cannot be used, and 3 only for the SCC credentials (binds: report-failure)
- [observable] the same command line always gives the same command, options and arguments (binds: parse-command-line)
- [observable] from the end of start-up on, the process never runs as root (binds: start-up)
- [observable] of the commands sync, mirror, import data and import repos, only one runs at a time on one database (binds: run-locked)
- [observable] the three mirror commands mirror a Repository only when its mirroring_enabled is true and it is not a redirected repository (binds: mirror-repositories)
- [observable] the metadata of a mirrored repository is replaced only after every file that it names is there (binds: mirror-repomd, mirror-debian)
- [observable] a downloaded file with a checksum in the metadata is stored only when its checksum is right (binds: download-files)
- [observable] the friendly_id of an SCC repository is its scc_id as text, and the friendly_id of a custom repository never has digits only (binds: store-scc-data, repos-custom-add)
- [observable] no command of `repos custom` changes an SCC repository (binds: find-repository)
- [observable] the SCC data never changes mirroring_enabled and last_mirrored_at of a Repository (binds: store-scc-data)
- [observable] no output of rmt-cli has the SCC password or the token of a repository (binds: write-log, scc-request, download-files)
- [observable] rmt-cli sends the password of a System to SCC only (binds: systems-scc-sync)
- [observable] rmt-cli sends requests only to the host of `scc.host`, to `scc.suse.com` for the product tree when `scc.host` has no value, and to the hosts of the external_url values of the repositories
- [observable] the two import commands send no request (binds: import-data, import-repos)
- [observable] a System with an scc_system_id leaves a DeregisteredSystem with that value when rmt-cli removes it (binds: delete-system)
- [observable] every line of a table has the same display width (binds: render-table)
- [observable] `clean packages` never removes a file that the current metadata of its repository names (binds: clean-packages)
- [observable] the only environment variables that change the behavior of rmt-cli are LANG, LC_CTYPE, LOG_TO_JOURNALD and RMT_TEST_ROOT; RMT_TEST_ROOT changes nothing for a process that starts as the user root (binds: select-language, write-log, start-up)
- [observable] the language of a run changes the text of messages and the answers that systems-purge and clean-packages accept (binds: message-text, systems-purge, clean-packages)
- [observable] a run without a question has the same exit code, database rows, files and requests in every language (binds: message-text)
- [observable] with the language `en`, every message is the English text of this specification (binds: message-text)
- [observable] no catalog file ends a run with an error (binds: message-text)
- [implementation] rmt-cli has at most 4 transfers open at the same time (binds: download-files)
- [implementation] a download is written to a temporary file first and then moved to its place (binds: download-files)
- [implementation] rmt-cli reads and deletes systems in groups of 500, and it sends them to SCC in batches of 50 (binds: systems-purge, systems-scc-sync)
- [implementation] rmt-cli does not keep the content of a package file in memory as a whole
- [implementation] rmt-cli reads the texts of the six other languages from the catalog files at run time, and the binary has no copy of them (binds: message-text)

## EXAMPLES

The examples share this setup, unless an example says otherwise:

- `RMT_TEST_ROOT` is the test directory `T`. `M` stands for the mirror
  directory `T/usr/share/rmt/public/repo`. It exists and is empty.
- `T/etc/rmt.conf` has the settings of the test database, and the SCC
  settings `host: http://127.0.0.1:8100/connect`, `username: user1` and
  `password: pass1`.
- A test server listens on `127.0.0.1:8100`. It plays SCC and the host
  of the repositories. It answers every request that the setup does not
  name with the status 404.
- `LOG_TO_JOURNALD` is `1`. The first log line, `<6>INFO: RMT version `
  with the Version of this specification, is not shown in the examples.
- `LANG` and `LC_CTYPE` are not set, so the language is `en`. The
  directory `T/usr/share/rmt/locale` has the twelve catalog files of
  DEPLOYMENT.
- Every example applies to each of the three engines. With SQLite 3,
  the configuration file names the database file `T/db/rmt.sqlite3`.
  "The database server does not run" is for MariaDB and PostgreSQL.
- The user of the process is `tester`. The time is 2026-12-25T10:00:00Z.
  Waits end at once.
- Every example starts from the rows below. `stdout` is standard output
  and `stderr` is standard error.

Products. Each has a Service with the id of the Product, the
release_stage `released`, the description `Test product`, no shortname
and no release_type:

| Id | Identifier | Version | Arch | Type | Name | Friendly version | Class | Free |
|---|---|---|---|---|---|---|---|---|
| 100 | SLES | 15.6 | x86_64 | base | Test Server | 15 SP6 | TS | false |
| 101 | sle-module-basesystem | 15.6 | x86_64 | module | Test Basesystem Module | 15 SP6 | MODULE | true |
| 102 | sle-ha | 15.6 | x86_64 | extension | Test High Availability | 15 SP6 | HA | false |
| 103 | sle-module-legacy | 15.6 | x86_64 | module | Test Legacy Module | 15 SP6 | MODULE | true |
| 110 | SLES | 15.7 | x86_64 | base | Test Server | 15 SP7 | TS | false |
| 111 | sle-module-basesystem | 15.7 | x86_64 | module | Test Basesystem Module | 15 SP7 | MODULE | true |
| 112 | sle-ha | 15.7 | x86_64 | extension | Test High Availability | 15 SP7 | HA | false |

ProductExtension rows (product, extension, root): (100, 101, 100) with
recommended true, (101, 102, 100), (100, 103, 100), (110, 111, 110) with
recommended true, (111, 112, 110).

Repositories. Each has the external_url `http://127.0.0.1:8100` followed
by its local_path, its name as description, autorefresh true and no
auth_token. The friendly_id of an SCC repository is its scc_id:

| Id | scc_id | Service | Name | local_path | enabled | installer_updates | mirroring_enabled | last_mirrored_at |
|---|---|---|---|---|---|---|---|---|
| 200 | 2000 | 100 | Test-Server-15.6-Updates | /test/server/15.6/x86_64/update/ | true | false | true | 2026-12-01T03:00:00Z |
| 201 | 2001 | 100 | Test-Server-15.6-Installer-Updates | /test/server/15.6/x86_64/installer/ | false | true | true | 2026-12-01T03:00:00Z |
| 202 | 2002 | 101 | Test-Basesystem-15.6-Updates | /test/basesystem/15.6/x86_64/update/ | true | false | true | 2026-12-01T03:00:00Z |
| 203 | 2003 | 102 | Test-HA-15.6-Updates | /test/ha/15.6/x86_64/update/ | true | false | false | none |
| 210 | 2010 | 110 | Test-Server-15.7-Updates | /test/server/15.7/x86_64/update/ | true | false | true | 2026-12-01T03:00:00Z |
| 211 | 2011 | 111 | Test-Basesystem-15.7-Updates | /test/basesystem/15.7/x86_64/update/ | true | false | true | 2026-12-01T03:00:00Z |
| 212 | 2012 | 112 | Test-HA-15.7-Updates | /test/ha/15.7/x86_64/update/ | true | false | true | 2026-12-01T03:00:00Z |
| 230 | none | none | My Tools | /tools/ | false | false | true | none |

Repository 230 is a custom repository with the friendly_id `my-tools`.

Subscription 1 has the regcode `CODE-TS`, the status ACTIVE and the
class TS.

Systems. Both have the system_information `{"cpus":2}`, no system_token,
and the registered_at 2026-11-01T08:00:00Z:

| Name | Id | login | password | hostname | last_seen_at | scc_registered_at | scc_system_id |
|---|---|---|---|---|---|---|---|
| S1 | 1 | SCC_s1 | pw1 | host1 | 2026-12-20T09:00:00Z | none | none |
| S2 | 2 | SCC_s2 | pw2 | host2 | 2026-08-01T09:00:00Z | 2026-08-02T04:00:00Z | 7002 |

S1 has the Activation 1 for the Service 100 with the Subscription 1, and
the Activation 2 for the Service 101. S2 has no Activation.

The test repository. The test server has these files below
`/test/server/15.6/x86_64/update/`, the source of Repository 200. Each
has the header `Last-Modified: Tue, 01 Dec 2026 02:00:00 GMT`:

| Path | Size | Content |
|---|---|---|
| repodata/repomd.xml | 600 | names `repodata/primary.xml.gz` with the type primary, its SHA256 checksum and its size |
| repodata/primary.xml.gz | 400 | names the two packages below with their SHA256 checksums and sizes |
| x86_64/alpha-1.0-1.x86_64.rpm | 1000 | a package with the arch x86_64 |
| src/alpha-1.0-1.src.rpm | 500 | a package with the arch src |

`R200` stands for the directory `M/test/server/15.6/x86_64/update`.

The test SCC data. Three lists that some examples use:

- The product list has one SccProduct: id 300, identifier `TestOS`,
  version `1.0`, arch `x86_64`, name `Test OS`, product_type base,
  product_class `TOS`. It has one SccRepository: id 3000, url
  `https://updates.example.com/tos/1.0/x86_64/`, name `TestOS-Pool`,
  enabled true, autorefresh false, installer_updates false. It has one
  extension: id 301, identifier `tos-module`, version `1.0`, arch
  `x86_64`, name `Test OS Module`, product_type module, recommended
  true, migration_extra false, without repositories and extensions. The
  lists of predecessor ids are empty.
- The repository list has one SccRepository: id 3000, with the url
  `https://updates.example.com/tos/1.0/x86_64/?tok3000`, enabled true and
  autorefresh false.
- The subscription list has one SccSubscription: id 9, regcode
  `CODE-9`, name `Test Subscription`, type `full`, status `ACTIVE`,
  system_limit 10, systems_count 1, product_classes `["TOS"]`.

"The test server has the test SCC data" means that it answers
`/connect/organizations/products`, `/connect/organizations/repositories`
and `/connect/organizations/subscriptions` with these lists.

### EXAMPLE: sync_stores_scc_data (of: sync)
GIVEN:
  the test server has the test SCC data
WHEN:
  `rmt-cli sync`
THEN:
  exit_code = 0
  stdout has these lines in this order:
    `<6>INFO: Downloading data from SCC`
    `<6>INFO: Loading product data from SCC`
    `<6>INFO: Updating products`
    `<6>INFO: Loading repository data from SCC`
    `<6>INFO: Updating repositories`
    `<6>INFO: Removing obsolete repositories`
    `<6>INFO: Loading subscription data from SCC`
    `<6>INFO: Updating subscriptions`
  the Products 300 and 301 exist, and the Service 300 exists
  a ProductExtension row (300, 301, 300) exists with recommended true
  a Repository exists with the scc_id 3000, the friendly_id `3000`, the
    external_url `https://updates.example.com/tos/1.0/x86_64/`, the
    auth_token `tok3000`, the local_path `/tos/1.0/x86_64/` and
    mirroring_enabled false
  the Subscription 9 exists with the kind full and the class TOS
  the Repositories 200 to 212 do not exist any more
  the Repository 230 exists

### EXAMPLE: sync_without_credentials (of: sync)
GIVEN:
  `T/etc/rmt.conf` has no `scc.password`
WHEN:
  `rmt-cli sync`
THEN:
  stderr contains `The SCC credentials are not configured correctly in '/etc/rmt.conf'. You can obtain them from https://scc.suse.com`
  exit_code = 3
  the test server got no request

### EXAMPLE: sync_with_rejected_credentials (of: sync)
GIVEN:
  the test server answers every request below `/connect` with the status 401
WHEN:
  `rmt-cli sync`
THEN:
  stderr contains `The SCC credentials are not configured correctly in '/etc/rmt.conf'.`
  exit_code = 3
  the database is not changed

### EXAMPLE: products_list_csv_with_filters (of: products-list)
GIVEN:
  the setup
WHEN:
  `rmt-cli products list --all --csv --name sle-ha --version "15 SP6"`
THEN:
  exit_code = 0
  stdout is:
    `ID,Product,Version,Arch,Product String,Release Stage,Mirror?,Last mirrored`
    `102,,15 SP6,x86_64,sle-ha/15.6/x86_64,released,false,`

### EXAMPLE: products_list_name_with_wildcards (of: products-list)
GIVEN:
  the setup
WHEN:
  `rmt-cli products list --all --csv --name "Test%Module"`
THEN:
  exit_code = 0
  stdout has the header line and three rows, for the products 101, 103
  and 111
WHEN:
  `rmt-cli products list --all --csv --name "Test_Server"`
THEN:
  exit_code = 0
  stdout has the header line and two rows, for the products 100 and 110

### EXAMPLE: products_list_without_match (of: products-list)
GIVEN:
  the setup
WHEN:
  `rmt-cli products list --name Nothing`
THEN:
  exit_code = 0
  stderr is `No matching products found in the database.`
  stdout is `Only enabled products are shown by default. Use the '--all' option to see all products.`

### EXAMPLE: products_enable_marks_mandatory_repository (of: products-change)
GIVEN:
  the setup
WHEN:
  `rmt-cli products enable sle-ha/15.6/x86_64`
THEN:
  exit_code = 0
  stdout is:
    `Found product by target sle-ha/15.6/x86_64: Test High Availability 15 SP6 x86_64.`
    `Enabling Test High Availability 15 SP6 x86_64:`
    `  Test High Availability 15 SP6 x86_64:`
    `    Enabled repository Test-HA-15.6-Updates.`
  the Repository 203 has mirroring_enabled true

### EXAMPLE: products_enable_includes_recommended_extension (of: products-change)
GIVEN:
  the setup
WHEN:
  `rmt-cli products enable 100`
THEN:
  exit_code = 0
  stdout is:
    `Found product by target 100: Test Server 15 SP6 x86_64.`
    `Enabling Test Server 15 SP6 x86_64:`
    `  Test Server 15 SP6 x86_64:`
    `    All repositories have already been enabled.`
    `  Test Basesystem Module 15 SP6 x86_64:`
    `    All repositories have already been enabled.`

### EXAMPLE: products_disable_unmarks_repositories (of: products-change)
GIVEN:
  the setup
WHEN:
  `rmt-cli products disable 100`
THEN:
  exit_code = 0
  stdout is:
    `Found product by target 100: Test Server 15 SP6 x86_64.`
    `Disabling Test Server 15 SP6 x86_64:`
    `  Test Server 15 SP6 x86_64:`
    `    Disabled repository Test-Server-15.6-Installer-Updates.`
    `    Disabled repository Test-Server-15.6-Updates.`
    an empty line
    `ESC[1mTo clean up downloaded files, run 'rmt-cli repos clean'ESC[22m`
  the Repositories 200 and 201 have mirroring_enabled false
  the Repository 202 has mirroring_enabled true

### EXAMPLE: products_enable_with_unknown_target (of: products-change)
GIVEN:
  the setup
WHEN:
  `rmt-cli products enable 999 sle-ha/15.6/x86_64`
THEN:
  the first line of stdout is `Product by ID 999 not found.`
  stderr contains `Product 999 could not be found and was not enabled.`
  exit_code = 1
  the Repository 203 has mirroring_enabled true

### EXAMPLE: products_enable_without_target (of: products-change)
GIVEN:
  the setup
WHEN:
  `rmt-cli products enable`
THEN:
  stderr contains `No product IDs supplied`
  exit_code = 1

### EXAMPLE: products_show_lists_repositories (of: products-show)
GIVEN:
  the setup
WHEN:
  `rmt-cli products show SLES/15.6/x86_64`
THEN:
  exit_code = 0
  stdout is:
    `Product: Test Server 15 SP6 x86_64 (ID: 100)`
    `Description: Test product`
    `Repositories:`
    `* Test-Server-15.6-Updates (id: 2000) (mandatory, enabled, mirrored at 2026-12-01 03:00:00 UTC)`
    `* Test-Server-15.6-Installer-Updates (id: 2001) (non-mandatory, enabled, mirrored at 2026-12-01 03:00:00 UTC)`

### EXAMPLE: products_show_unknown_product (of: products-show)
GIVEN:
  the setup
WHEN:
  `rmt-cli products show 999`
THEN:
  stdout is `Product by ID 999 not found.`
  exit_code = 0

### EXAMPLE: repos_list_csv (of: repos-list)
GIVEN:
  the setup
WHEN:
  `rmt-cli repos list --csv`
THEN:
  exit_code = 0
  stdout has 7 lines
  line 1 is `ID,Product,Description,Mandatory?,Mirror?,Last mirrored`
  line 2 is `2002,Test-Basesystem-15.6-Updates,Test-Basesystem-15.6-Updates,true,true,2026-12-01 03:00:00 UTC`
  line 5 is `2001,Test-Server-15.6-Installer-Updates,Test-Server-15.6-Installer-Updates,false,true,2026-12-01 03:00:00 UTC`
  no line has `my-tools` or `2003`

### EXAMPLE: repos_list_nothing_enabled (of: repos-list)
GIVEN:
  no Repository has mirroring_enabled true
WHEN:
  `rmt-cli repos list`
THEN:
  exit_code = 0
  stderr is `No repositories enabled.`
  stdout is `Only enabled repositories are shown by default. Use the '--all' option to see all repositories.`

### EXAMPLE: repos_enable_one (of: repos-change)
GIVEN:
  the setup
WHEN:
  `rmt-cli repos enable 2003`
THEN:
  exit_code = 0
  stdout is `Repository by ID 2003 successfully enabled.`
  the Repository 203 has mirroring_enabled true

### EXAMPLE: repos_disable_with_unknown_id (of: repos-change)
GIVEN:
  the setup
WHEN:
  `rmt-cli repos disable 2000,4711`
THEN:
  stdout is `Repository by ID 2000 successfully disabled.`
  stderr is:
    `Repository by ID 4711 not found.`
    `Repository by ID 4711 could not be found and was not disabled.`
  exit_code = 1
  the Repository 200 has mirroring_enabled false

### EXAMPLE: repos_enable_without_id (of: repos-change)
GIVEN:
  the setup
WHEN:
  `rmt-cli repos enable`
THEN:
  stderr contains `No repository IDs supplied`
  exit_code = 1

### EXAMPLE: repos_clean_nothing_to_do (of: repos-clean)
GIVEN:
  the setup
WHEN:
  `rmt-cli repos clean`
THEN:
  exit_code = 0
  stdout is `RMT only found locally mirrored files of repositories that are marked to be mirrored.`

### EXAMPLE: repos_clean_removes_files (of: repos-clean)
GIVEN:
  the file `M/test/ha/15.6/x86_64/update/x86_64/ha-1.rpm` exists, with a
    DownloadedFile row that has the file_size 2048
  standard input has the line `yes`
WHEN:
  `rmt-cli repos clean`
THEN:
  exit_code = 0
  stdout has `Deleting locally mirrored files from repository 'Test-HA-15.6-Updates'...`
  stdout ends with `ESC[32mClean finished. An estimated 2 KB was removed.ESC[0m` and a line break
  the directory `M/test/ha/15.6/x86_64/update` does not exist
  the DownloadedFile row does not exist
  the Repository 203 exists

### EXAMPLE: repos_clean_cancelled (of: repos-clean)
GIVEN:
  the file `M/test/ha/15.6/x86_64/update/x86_64/ha-1.rpm` exists
  standard input has the line `no`
WHEN:
  `rmt-cli repos clean`
THEN:
  exit_code = 0
  stdout ends with an empty line and `Clean cancelled.`
  the file exists

### EXAMPLE: repos_clean_cannot_remove (of: repos-clean)
GIVEN:
  the file `M/test/ha/15.6/x86_64/update/x86_64/ha-1.rpm` exists
  the user cannot remove entries of the directory `M/test/ha/15.6/x86_64`
WHEN:
  `rmt-cli repos clean --no-confirmation`
THEN:
  stderr contains the text of the failure
  exit_code = 1

### EXAMPLE: repos_clean_answer_is_yes_in_german (of: repos-clean)
GIVEN:
  `LANG` is `de_DE.UTF-8`
  the file `M/test/ha/15.6/x86_64/update/x86_64/ha-1.rpm` exists, with a
    DownloadedFile row that has the file_size 2048
  standard input has the line `yes`
WHEN:
  `rmt-cli repos clean`
THEN:
  exit_code = 0
  stdout has a line that ends with `  Nur 'yes' wird akzeptiert.`
  stdout has `Löschen von lokal gespiegelten Dateien aus dem Repository 'Test-HA-15.6-Updates'...`
  stdout ends with `ESC[32mBereinigung beendet. Es wurden etwa 2 KB entfernt.ESC[0m` and a line break
  the directory `M/test/ha/15.6/x86_64/update` does not exist

### EXAMPLE: repos_clean_german_answer_is_not_accepted (of: repos-clean)
GIVEN:
  `LANG` is `de_DE.UTF-8`
  the file `M/test/ha/15.6/x86_64/update/x86_64/ha-1.rpm` exists
  standard input has the line `ja`
WHEN:
  `rmt-cli repos clean`
THEN:
  exit_code = 0
  stdout ends with an empty line and `Bereinigung abgebrochen.`
  the file exists

### EXAMPLE: repos_custom_add_creates_repository (of: repos-custom-add)
GIVEN:
  the setup
WHEN:
  `rmt-cli repos custom add http://127.0.0.1:8100/extra "Extra Repo"`
THEN:
  exit_code = 0
  stdout is `Successfully added custom repository.`
  a Repository exists with the friendly_id `extra-repo`, the name
    `Extra Repo`, the external_url `http://127.0.0.1:8100/extra/`, the
    local_path `/extra/`, scc_id none, enabled false and
    mirroring_enabled true

### EXAMPLE: repos_custom_add_keeps_token (of: repos-custom-add)
GIVEN:
  the setup
WHEN:
  `rmt-cli repos custom add "http://127.0.0.1:8100/extra?tok1" "My Tools"`
THEN:
  exit_code = 0
  a Repository exists with the friendly_id `my-tools-1`, the external_url
    `http://127.0.0.1:8100/extra`, the auth_token `tok1` and the
    local_path `/extra`

### EXAMPLE: repos_custom_add_existing_url (of: repos-custom-add)
GIVEN:
  the setup
WHEN:
  `rmt-cli repos custom add http://127.0.0.1:8100/tools/ Other`
THEN:
  stderr is:
    `ESC[31mA repository by the URL http://127.0.0.1:8100/tools/ already exists (ID my-tools).ESC[0m`
    `Couldn't add custom repository.`
  exit_code = 1
  no Repository has the friendly_id `other`

### EXAMPLE: repos_custom_add_numeric_id (of: repos-custom-add)
GIVEN:
  the setup
WHEN:
  `rmt-cli repos custom add http://127.0.0.1:8100/n/ 12345`
THEN:
  stderr contains `Please provide a non-numeric ID for your custom repository.`
  exit_code = 1

### EXAMPLE: repos_custom_list_table (of: repos-custom-list)
GIVEN:
  the setup
WHEN:
  `rmt-cli repos custom list`
THEN:
  exit_code = 0
  stdout is:
    `+----------+----------+------------------------------+---------------+---------+---------------+`
    `| ID       | Name     | URL                          | Mandatory?    | Mirror? | Last Mirrored |`
    `+----------+----------+------------------------------+---------------+---------+---------------+`
    `| my-tools | My Tools | http://127.0.0.1:8100/tools/ | Not Mandatory | Mirror  |               |`
    `+----------+----------+------------------------------+---------------+---------+---------------+`

### EXAMPLE: repos_custom_list_empty (of: repos-custom-list)
GIVEN:
  the Repository 230 does not exist
WHEN:
  `rmt-cli repos custom list`
THEN:
  stderr contains `No custom repositories found.`
  exit_code = 1

### EXAMPLE: repos_custom_remove_by_other_name (of: repos-custom-remove)
GIVEN:
  the setup
WHEN:
  `rmt-cli repos custom rm my-tools`
THEN:
  exit_code = 0
  stdout is `Removed custom repository by ID my-tools.`
  the Repository 230 does not exist

### EXAMPLE: repos_custom_remove_unknown (of: repos-custom-remove)
GIVEN:
  the setup
WHEN:
  `rmt-cli repos custom remove nothing`
THEN:
  stderr contains `Repository by ID nothing not found.`
  exit_code = 1

### EXAMPLE: repos_custom_products_table (of: repos-custom-products)
GIVEN:
  a RepositoryService row exists for the Repository 230 and the Service 100
WHEN:
  `rmt-cli repos custom products my-tools`
THEN:
  exit_code = 0
  stdout is:
    `+------------+--------------+-----------------+----------------------+`
    `| Product ID | Product Name | Product Version | Product Architecture |`
    `+------------+--------------+-----------------+----------------------+`
    `| 100        | Test Server  | 15 SP6          | x86_64               |`
    `+------------+--------------+-----------------+----------------------+`

### EXAMPLE: repos_custom_products_none (of: repos-custom-products)
GIVEN:
  the setup
WHEN:
  `rmt-cli repos custom products my-tools`
THEN:
  stderr contains `No products attached to repository.`
  exit_code = 1

### EXAMPLE: repos_custom_attach_to_product (of: repos-custom-attach)
GIVEN:
  the setup
WHEN:
  `rmt-cli repos custom attach my-tools 100`
THEN:
  exit_code = 0
  stdout is `Attached repository to product 'Test Server'.`
  a RepositoryService row exists for the Repository 230 and the Service 100

### EXAMPLE: repos_custom_attach_unknown_product (of: repos-custom-attach)
GIVEN:
  the setup
WHEN:
  `rmt-cli repos custom attach my-tools 999`
THEN:
  stderr contains `Cannot find product by ID 999.`
  exit_code = 1

### EXAMPLE: repos_custom_detach_not_attached (of: repos-custom-attach)
GIVEN:
  the setup
WHEN:
  `rmt-cli repos custom detach my-tools 100`
THEN:
  stderr contains `Repository by ID my-tools is not attached to product 'Test Server'.`
  exit_code = 1

### EXAMPLE: mirror_all_one_repository (of: mirror-all)
GIVEN:
  only the Repository 200 has mirroring_enabled true
  the test server has the file `/suma/product_tree.json`
WHEN:
  `rmt-cli mirror`
THEN:
  exit_code = 0
  the file `T/usr/share/rmt/public/suma/product_tree.json` exists
  the file `R200/x86_64/alpha-1.0-1.x86_64.rpm` exists
  stdout has `<6>INFO: ESC[32mTotal mirrored repositories: 1ESC[0m`
  stdout has `<6>INFO: ESC[32mTotal transferred files: 3ESC[0m`
  the Repository 200 has the last_mirrored_at 2026-12-25T10:00:00Z

### EXAMPLE: mirror_all_nothing_marked (of: mirror-all)
GIVEN:
  no Repository has mirroring_enabled true
WHEN:
  `rmt-cli mirror all`
THEN:
  stderr contains `There are no repositories marked for mirroring.`
  exit_code = 1

### EXAMPLE: mirror_repository_downloads_files (of: mirror-repository)
GIVEN:
  the setup
WHEN:
  `rmt-cli mirror repository 2000`
THEN:
  exit_code = 0
  the files `R200/repodata/repomd.xml`, `R200/repodata/primary.xml.gz`
    and `R200/x86_64/alpha-1.0-1.x86_64.rpm` exist
  each of them has the modification time 2026-12-01T02:00:00Z and the mode 0644
  the file `R200/src/alpha-1.0-1.src.rpm` does not exist
  the directory `R200/.tmp_metadata` does not exist
  a DownloadedFile row exists for `R200/x86_64/alpha-1.0-1.x86_64.rpm` with the file_size 1000
  stdout has `<6>INFO: Repository metadata signatures are missing`
  stdout has `<6>INFO: DOWN-ARROW alpha-1.0-1.x86_64.rpm`
  stdout ends with these lines:
    `<6>INFO: ESC[32mTotal mirrored repositories: 1ESC[0m`
    `<6>INFO: ESC[32mTotal transferred files: 3ESC[0m`
    `<6>INFO: ESC[32mTotal transferred file size: 1.95 KBESC[0m`
    `<6>INFO: ESC[32mTotal Mirror Time: 00:00:00ESC[0m`
    `<6>INFO: ESC[32mMirroring complete.ESC[0m`
  the Repository 200 has the last_mirrored_at 2026-12-25T10:00:00Z

### EXAMPLE: mirror_repository_unknown_id (of: mirror-repository)
GIVEN:
  the setup
WHEN:
  `rmt-cli mirror repository 4711`
THEN:
  stdout has `<4>WARN: ESC[31mRepository with ID 4711 not found.ESC[0m`
  stderr contains `The command exited with errors.`
  exit_code = 1

### EXAMPLE: mirror_repository_without_id (of: mirror-repository)
GIVEN:
  the setup
WHEN:
  `rmt-cli mirror repository`
THEN:
  stderr contains `No repository IDs supplied`
  exit_code = 1

### EXAMPLE: mirror_product_mirrors_marked_repositories (of: mirror-product)
GIVEN:
  the Repository 201 has mirroring_enabled false
WHEN:
  `rmt-cli mirror product SLES/15.6/x86_64`
THEN:
  exit_code = 0
  the file `R200/x86_64/alpha-1.0-1.x86_64.rpm` exists
  stdout has `<6>INFO: ESC[32mTotal mirrored repositories: 1ESC[0m`

### EXAMPLE: mirror_product_unknown_id (of: mirror-product)
GIVEN:
  the setup
WHEN:
  `rmt-cli mirror product 999`
THEN:
  stdout has `<4>WARN: ESC[31mProduct with ID 999 not found.ESC[0m`
  stderr contains `The command exited with errors.`
  exit_code = 1

### EXAMPLE: import_data_reads_files (of: import-data)
GIVEN:
  the directory `T/in` has the files `organizations_products.json`,
    `organizations_repositories.json` and
    `organizations_subscriptions.json` with the test SCC data
WHEN:
  `rmt-cli import data T/in`
THEN:
  exit_code = 0
  stdout has `<6>INFO: Importing SCC data from T/in`
  the Products 300 and 301 exist
  a Repository exists with the scc_id 3000 and the auth_token `tok3000`
  the Repositories 200 to 212 exist
  the test server got no request

### EXAMPLE: import_data_missing_files (of: import-data)
GIVEN:
  the directory `T/in` has only the file `organizations_products.json`
WHEN:
  `rmt-cli import data T/in`
THEN:
  stderr contains `Missing data files: organizations_repositories.json, organizations_subscriptions.json`
  exit_code = 1
  the database is not changed

### EXAMPLE: import_repos_from_export (of: import-repos)
GIVEN:
  the directory `T/in` has `repos.json` with one entry for the
    external_url of the Repository 200
  `T/in/test/server/15.6/x86_64/update` has the four files of the test repository
WHEN:
  `rmt-cli import repos T/in`
THEN:
  exit_code = 0
  the file `R200/x86_64/alpha-1.0-1.x86_64.rpm` exists
  the Repository 200 has the last_mirrored_at 2026-12-25T10:00:00Z and
    its old external_url
  stdout has `<4>WARN: Failed to import the suma product tree: Could not mirror SUSE Manager product tree with error:`
  the test server got no request

### EXAMPLE: import_repos_without_settings_file (of: import-repos)
GIVEN:
  the directory `T/in` exists and is empty
WHEN:
  `rmt-cli import repos T/in`
THEN:
  stderr contains `T/in/repos.json does not exist.`
  exit_code = 1

### EXAMPLE: export_data_writes_files (of: export-data)
GIVEN:
  the test server has the test SCC data, and it answers
    `/connect/organizations/products/unscoped` and
    `/connect/organizations/orders` with `[]`
  the directory `T/out` exists and is empty
WHEN:
  `rmt-cli export data T/out`
THEN:
  exit_code = 0
  `T/out` has the files `organizations_products.json`,
    `organizations_products_unscoped.json`,
    `organizations_repositories.json`,
    `organizations_subscriptions.json` and `organizations_orders.json`
  `T/out/organizations_orders.json` has the content `[]`
  the product list in `T/out/organizations_products.json` has one entry with the id 300
  the database is not changed

### EXAMPLE: export_data_directory_not_writable (of: export-data)
GIVEN:
  the directory `T/ro` exists, and the user cannot write to it
WHEN:
  `rmt-cli export data T/ro`
THEN:
  stderr contains `T/ro is not writable by user tester.`
  exit_code = 1
  the test server got no request

### EXAMPLE: export_settings_writes_repos_file (of: export-settings)
GIVEN:
  the directory `T/out` exists and is empty
WHEN:
  `rmt-cli export settings T/out`
THEN:
  exit_code = 0
  stdout is `Settings saved at T/out/repos.json.`
  `T/out/repos.json` is a JSON list with 7 entries
  its first entry is `{"url":"http://127.0.0.1:8100/test/server/15.6/x86_64/update/","auth_token":""}`
  its last entry has the url `http://127.0.0.1:8100/tools/`

### EXAMPLE: export_settings_path_is_no_directory (of: export-settings)
GIVEN:
  `T/nothing` does not exist
WHEN:
  `rmt-cli export settings T/nothing`
THEN:
  stderr contains `T/nothing is not a directory.`
  exit_code = 1

### EXAMPLE: export_repos_mirrors_into_directory (of: export-repos)
GIVEN:
  the directory `T/out` has `repos.json` with one entry for the
    external_url of the Repository 200
  the test server has the file `/suma/product_tree.json`
WHEN:
  `rmt-cli export repos T/out`
THEN:
  exit_code = 0
  the files `T/out/suma/product_tree.json` and
    `T/out/test/server/15.6/x86_64/update/x86_64/alpha-1.0-1.x86_64.rpm` exist
  `M` is empty
  no DownloadedFile row exists
  the Repository 200 has the last_mirrored_at 2026-12-01T03:00:00Z

### EXAMPLE: export_repos_unknown_url (of: export-repos)
GIVEN:
  the directory `T/out` has `repos.json` with one entry with the url
    `http://127.0.0.1:8100/unknown/`
WHEN:
  `rmt-cli export repos T/out`
THEN:
  stderr contains `repository by URL http://127.0.0.1:8100/unknown/ does not exist in database`
  exit_code = 0

### EXAMPLE: export_repos_without_settings_file (of: export-repos)
GIVEN:
  the directory `T/out` exists and is empty
WHEN:
  `rmt-cli export repos T/out`
THEN:
  stderr contains `T/out/repos.json does not exist.`
  exit_code = 1

### EXAMPLE: systems_list_table (of: systems-list)
GIVEN:
  the setup
WHEN:
  `rmt-cli systems list`
THEN:
  exit_code = 0
  stdout is:
    `+--------+----------+-------------------------+-------------------------+-----------------------------------+`
    `| Login  | Hostname | Registration time       | Last seen               | Products                          |`
    `+--------+----------+-------------------------+-------------------------+-----------------------------------+`
    `| SCC_s2 | host2    | 2026-11-01 08:00:00 UTC | 2026-08-01 09:00:00 UTC |                                   |`
    `| SCC_s1 | host1    | 2026-11-01 08:00:00 UTC | 2026-12-20 09:00:00 UTC | SLES/15.6/x86_64                  |`
    `|        |          |                         |                         | (Regcode: CODE-TS)                |`
    `|        |          |                         |                         | sle-module-basesystem/15.6/x86_64 |`
    `+--------+----------+-------------------------+-------------------------+-----------------------------------+`
    `Showing last 20 registrations. Use the '--all' option to see all registered systems.`

### EXAMPLE: systems_list_limit (of: systems-list)
GIVEN:
  the setup
WHEN:
  `rmt-cli systems list -l 1`
THEN:
  exit_code = 0
  stdout has one table row, for `SCC_s2`
  the last line of stdout is `Showing last 1 registrations. Use the '--all' option to see all registered systems.`

### EXAMPLE: systems_list_without_systems (of: systems-list)
GIVEN:
  the database has no System
WHEN:
  `rmt-cli systems list`
THEN:
  exit_code = 0
  stderr is `There are no systems registered to this RMT instance.`
  stdout is empty

### EXAMPLE: systems_scc_sync_sends_changed_systems (of: systems-scc-sync)
GIVEN:
  a DeregisteredSystem exists with the scc_system_id 7009
  the test server answers `PUT /connect/organizations/systems` with
    `{"systems":[{"id":7001,"login":"SCC_s1"}]}`
  the test server answers `DELETE /connect/organizations/systems/7009`
    with the status 204
WHEN:
  `rmt-cli systems scc-sync`
THEN:
  exit_code = 0
  stdout has `<6>INFO: Syncing 1 updated system(s) to SCC`
  the body of the PUT request has one system with the login `SCC_s1`,
    the password `pw1`, the hostname `host1`, the hwinfo `{"cpus":2}`
    and two products
  the product with the id 100 has the regcode `CODE-TS`, and the product
    with the id 101 has no member regcode
  the system has no members system_token, online_at and system_profiles
  the System S1 has the scc_system_id 7001 and the scc_registered_at 2026-12-25T10:00:00Z
  stdout has `<6>INFO: Syncing de-registered system 7009 to SCC`
  no DeregisteredSystem exists
  stdout does not have `pw1`

### EXAMPLE: systems_scc_sync_disabled (of: systems-scc-sync)
GIVEN:
  `T/etc/rmt.conf` has `scc.sync_systems: false`
WHEN:
  `rmt-cli systems scc-sync`
THEN:
  exit_code = 0
  stdout is `<4>WARN: Syncing systems to SCC is disabled by the configuration file, exiting.`
  the test server got no request

### EXAMPLE: systems_scc_sync_without_credentials (of: systems-scc-sync)
GIVEN:
  `T/etc/rmt.conf` has no `scc.username`
WHEN:
  `rmt-cli systems scc-sync`
THEN:
  stderr contains `The SCC credentials are not configured correctly in '/etc/rmt.conf'.`
  exit_code = 3

### EXAMPLE: systems_scc_sync_rejected_systems (of: systems-scc-sync)
GIVEN:
  a DeregisteredSystem exists with the scc_system_id 7009
  the test server answers `PUT /connect/organizations/systems` with the status 500
  the test server answers `DELETE /connect/organizations/systems/7009`
    with the status 404
WHEN:
  `rmt-cli systems scc-sync`
THEN:
  exit_code = 0
  stdout has a line that starts with `<3>ERROR: Failed to sync systems: `
  the System S1 has no scc_system_id
  no DeregisteredSystem exists

### EXAMPLE: systems_remove_by_login (of: systems-remove)
GIVEN:
  the setup
WHEN:
  `rmt-cli systems remove SCC_s2`
THEN:
  exit_code = 0
  stdout is `Successfully removed system with login SCC_s2.`
  the System S2 does not exist
  a DeregisteredSystem exists with the scc_system_id 7002

### EXAMPLE: systems_remove_unknown_login (of: systems-remove)
GIVEN:
  the setup
WHEN:
  `rmt-cli systems remove SCC_nobody`
THEN:
  stderr contains `System with login SCC_nobody not found.`
  exit_code = 1

### EXAMPLE: systems_purge_default_date (of: systems-purge)
GIVEN:
  the setup
WHEN:
  `rmt-cli systems purge --no-confirmation`
THEN:
  exit_code = 0
  stdout is:
    `1 systems last seen before 2026-09-25`
    `+--------+----------+-------------------------+-------------------------+----------+`
    `| Login  | Hostname | Registration time       | Last seen               | Products |`
    `+--------+----------+-------------------------+-------------------------+----------+`
    `| SCC_s2 | host2    | 2026-11-01 08:00:00 UTC | 2026-08-01 09:00:00 UTC |          |`
    `+--------+----------+-------------------------+-------------------------+----------+`
    `Purged all systems that have not contacted this RMT since 2026-09-25.`
  the System S2 does not exist
  the System S1 exists

### EXAMPLE: systems_purge_quiet (of: systems-purge)
GIVEN:
  the setup
WHEN:
  `rmt-cli systems purge -q --no-confirmation --before 2026-12-01`
THEN:
  exit_code = 0
  stdout is:
    `1 systems destroyed`
    `Purged all systems that have not contacted this RMT since 2026-12-01.`
  the System S2 does not exist

### EXAMPLE: systems_purge_declined (of: systems-purge)
GIVEN:
  standard input has the lines `maybe` and `n`
WHEN:
  `rmt-cli systems purge`
THEN:
  exit_code = 0
  stderr is `Please answer y/n`
  stdout has the question `Do you want to delete all the matching systems that contacted this RMT before 2026-09-25? (y/n) ` twice
  the System S2 exists

### EXAMPLE: systems_purge_no_match (of: systems-purge)
GIVEN:
  the setup
WHEN:
  `rmt-cli systems purge --no-confirmation --before 2026-01-01`
THEN:
  exit_code = 0
  stderr is `No systems to be purged on this RMT instance. All systems have contacted RMT after 2026-01-01.`
  stdout is empty

### EXAMPLE: systems_purge_date_forms (of: systems-purge)
GIVEN:
  the setup
WHEN:
  `rmt-cli systems purge --no-confirmation --before VALUE` runs once
  for each of these values: `2026-01-02`, `20260102`, `2026/01/02`,
  `2.1.2026`, `02/01/2026`, `2 Jan 2026`, `January 2, 2026`,
  `2026-01-02T23:30:00-05:00`, `Fri, 02 Jan 2026 10:11:12 +0100` and
  `Fri Jan  2 10:11:12 CET 2026`
THEN:
  each run has the exit_code 0
  stderr of each run is `No systems to be purged on this RMT instance. All systems have contacted RMT after 2026-01-02.`

### EXAMPLE: systems_purge_date_forms_not_accepted (of: systems-purge)
GIVEN:
  the setup
WHEN:
  `rmt-cli systems purge --no-confirmation --before VALUE` runs once
  for each of these values: `28`, `26-01-02`, `01/13/2026`,
  `2026-02-30` and `2 Januar 2026`
THEN:
  stderr of each run contains `The given date does not follow the proper format. Ensure it follows this format '<year>-<month>-<day>'.`
  each run has the exit_code 1
  no System was removed

### EXAMPLE: systems_purge_bad_date (of: systems-purge)
GIVEN:
  the setup
WHEN:
  `rmt-cli systems purge --before yesterday`
THEN:
  stderr contains `The given date does not follow the proper format. Ensure it follows this format '<year>-<month>-<day>'.`
  exit_code = 1
  the System S2 exists

### EXAMPLE: systems_purge_answer_in_german (of: systems-purge)
GIVEN:
  `LANG` is `de_DE.UTF-8`
  standard input has the lines `y` and `J`
WHEN:
  `rmt-cli systems purge`
THEN:
  exit_code = 0
  stderr is `Bitte antworten Sie j/n`
  stdout has the question `Möchten Sie alle passenden Systeme löschen, die vor 2026-09-25 mit diesem RMT in Kontakt getreten sind? (j/n) ` twice
  the last line of stdout is `Alle Systeme, die seit 2026-09-25 nicht mit diesem RMT in Kontakt getreten sind, wurden entfernt.`
  the System S2 does not exist

### EXAMPLE: clean_packages_dry_run (of: clean-packages)
GIVEN:
  `rmt-cli mirror repository 2000` ran before
  the file `R200/x86_64/old-0.9-1.x86_64.rpm` exists with 300 bytes and a
    modification time of 3 days ago, and a DownloadedFile row has its path
WHEN:
  `rmt-cli clean packages --non-interactive --dry-run --verbose`
THEN:
  exit_code = 0
  stdout has `RMT found repomd.xml files: 1 file.`
  stdout has `ESC[1mDirectory: R200ESC[0m`
  stdout has `  Cleaned 'x86_64/old-0.9-1.x86_64.rpm' (300 Bytes), 1 database entry.`
  stdout has `Cleaned 1 file (300 Bytes), 1 database entry.`
  stdout has `ESC[32;1mTotal: cleaned 1 file (300 Bytes), 1 database entry.ESC[0m`
  the file and its DownloadedFile row exist

### EXAMPLE: clean_packages_removes_dangling_file (of: clean-packages)
GIVEN:
  the GIVEN of clean_packages_dry_run
WHEN:
  `rmt-cli clean packages -n`
THEN:
  exit_code = 0
  the file `R200/x86_64/old-0.9-1.x86_64.rpm` and its DownloadedFile row do not exist
  the file `R200/x86_64/alpha-1.0-1.x86_64.rpm` exists

### EXAMPLE: clean_packages_keeps_young_file (of: clean-packages)
GIVEN:
  `rmt-cli mirror repository 2000` ran before
  the file `R200/x86_64/new-2.0-1.x86_64.rpm` exists with a modification
    time of 1 hour ago
WHEN:
  `rmt-cli clean packages -n`
THEN:
  exit_code = 0
  stdout has `ESC[32;1mNo dangling packages have been found!ESC[0m`
  the file exists

### EXAMPLE: clean_packages_without_repositories (of: clean-packages)
GIVEN:
  the setup
WHEN:
  `rmt-cli clean packages`
THEN:
  exit_code = 0
  stdout has `ESC[31;1mRMT found no repomd.xml files. Check if RMT is properly configured.ESC[0m`

### EXAMPLE: clean_packages_unreadable_metadata (of: clean-packages)
GIVEN:
  `rmt-cli mirror repository 2000` ran before
  the file `R200/repodata/primary.xml.gz` now has the content `broken`
WHEN:
  `rmt-cli clean packages -n`
THEN:
  stderr contains the text of the failure
  exit_code = 1
  the file `R200/x86_64/alpha-1.0-1.x86_64.rpm` exists

### EXAMPLE: clean_packages_answer_in_german (of: clean-packages)
GIVEN:
  `LANG` is `de_DE.UTF-8`
  the GIVEN of clean_packages_dry_run
  standard input has the line `ja`
WHEN:
  `rmt-cli clean packages`
THEN:
  exit_code = 0
  stdout has the line `  Nur 'ja' wird akzeptiert.`
  the last line of stdout is `ESC[32;1mGesamt: 1 Datei (300 Bytes), 1 Datenbankeintrag bereinigt.ESC[0m`
  the file `R200/x86_64/old-0.9-1.x86_64.rpm` does not exist

### EXAMPLE: clean_packages_english_answer_in_german (of: clean-packages)
GIVEN:
  `LANG` is `de_DE.UTF-8`
  the GIVEN of clean_packages_dry_run
  standard input has the line `yes`
WHEN:
  `rmt-cli clean packages`
THEN:
  exit_code = 0
  stdout ends with an empty line and `Bereinigung abgebrochen.`
  the file `R200/x86_64/old-0.9-1.x86_64.rpm` exists

### EXAMPLE: version_prints_version (of: version)
GIVEN:
  the database server does not run
WHEN:
  `rmt-cli --version`
THEN:
  stdout is one line, the Version of this specification
  exit_code = 0

### EXAMPLE: version_with_debug (of: version)
GIVEN:
  the setup
WHEN:
  `rmt-cli version --debug`
THEN:
  stdout has two lines
  the first line is the Version of this specification
  the second line is `Spec-SHA256: ` followed by 64 hexadecimal digits
  exit_code = 0

### EXAMPLE: help_top_level (of: help)
GIVEN:
  the setup
WHEN:
  `rmt-cli help`
THEN:
  exit_code = 0
  stdout is the block below

```
Commands:
  rmt-cli sync      # Sync database with SUSE Customer Center
  rmt-cli products  # List and modify products
  rmt-cli repos     # List and modify repositories
  rmt-cli mirror    # Mirror repositories
  rmt-cli import    # Import commands for Offline Sync
  rmt-cli export    # Export commands for Offline Sync
  rmt-cli systems   # List and manipulate registered systems
  rmt-cli clean     # Clean dangling files and their database entries
  rmt-cli version   # Show RMT version

Options:
  -d, [--debug], [--no-debug], [--skip-debug]  # Enable debug output

Run 'rmt-cli help [COMMAND]' for more information on a command and its subcommands.

Do you have any suggestions for improvement? We would love to hear from you!
Check out https://github.com/SUSE/rmt/issues/new
```

### EXAMPLE: help_for_command (of: help)
GIVEN:
  the setup
WHEN:
  `rmt-cli systems help list`
THEN:
  exit_code = 0
  stdout is the block below

```
Usage:
  rmt-cli systems list

Options:
  -l, [--limit=N]                                                            # Number of systems to display
                                                                             # Default: 20
  -a, [--all], [--no-all], [--skip-all]                                      # List all registered systems
      [--proxy-byos-mode], [--no-proxy-byos-mode], [--skip-proxy-byos-mode]  # Filter BYOS systems using RMT as a proxy
      [--csv], [--no-csv], [--skip-csv]                                      # Output data in CSV format

List registered systems.
```

### EXAMPLE: help_unknown_command (of: help)
GIVEN:
  the setup
WHEN:
  `rmt-cli help foo`
THEN:
  stderr contains `Could not find command "foo".`
  exit_code = 1

### EXAMPLE: parse_accepts_prefixes (of: parse-command-line)
GIVEN:
  the setup
WHEN:
  `rmt-cli prod li --all --csv --name sle-ha --version "15 SP6"`
THEN:
  the result is that of `rmt-cli products list --all --csv --name sle-ha --version "15 SP6"`

### EXAMPLE: parse_ambiguous_prefix (of: parse-command-line)
GIVEN:
  the setup
WHEN:
  `rmt-cli s`
THEN:
  stderr contains `Ambiguous command s matches [sync, systems]`
  exit_code = 1

### EXAMPLE: parse_missing_argument (of: parse-command-line)
GIVEN:
  the setup
WHEN:
  `rmt-cli products show`
THEN:
  stderr is:
    `ERROR: "rmt-cli products show" was called with no arguments`
    `Usage: "rmt-cli products show TARGET"`
  exit_code = 1

### EXAMPLE: parse_too_many_arguments (of: parse-command-line)
GIVEN:
  the setup
WHEN:
  `rmt-cli repos custom add a b c`
THEN:
  stderr is:
    `ERROR: "rmt-cli repos custom add" was called with arguments ["a", "b", "c"]`
    `Usage: "rmt-cli repos custom add URL NAME"`
  exit_code = 1

### EXAMPLE: parse_unknown_option_is_an_argument (of: parse-command-line)
GIVEN:
  the setup
WHEN:
  `rmt-cli products list --foo`
THEN:
  stderr is:
    `ERROR: "rmt-cli products list" was called with arguments ["--foo"]`
    `Usage: "rmt-cli products list"`
  exit_code = 1

### EXAMPLE: parse_option_forms_for_values (of: parse-command-line)
GIVEN:
  the setup
WHEN:
  each of these command lines runs: `rmt-cli systems list -l5`,
  `rmt-cli systems list -l=5`, `rmt-cli systems list --limit=5` and
  `rmt-cli systems list -l 9 -l 5`
THEN:
  each run has the stdout and the exit_code of
  `rmt-cli systems list --limit 5`

### EXAMPLE: parse_boolean_option_with_value (of: parse-command-line)
GIVEN:
  the setup
WHEN:
  each of these command lines runs:
  `rmt-cli products list --all --csv=false`,
  `rmt-cli products list --all --csv false` and
  `rmt-cli products list --csv --all --no-csv`
THEN:
  each run has the stdout and the exit_code of
  `rmt-cli products list --all`
WHEN:
  `rmt-cli products list --all --csv=true`
THEN:
  the run has the stdout and the exit_code of
  `rmt-cli products list --all --csv`
WHEN:
  `rmt-cli products list --csv=maybe`
THEN:
  stderr is:
    `ERROR: "rmt-cli products list" was called with arguments ["maybe"]`
    `Usage: "rmt-cli products list"`
  exit_code = 1

### EXAMPLE: parse_combined_short_options (of: parse-command-line)
GIVEN:
  the setup
WHEN:
  `rmt-cli clean packages -nv --dry-run`
THEN:
  the run has the stdout and the exit_code of
  `rmt-cli clean packages --non-interactive --verbose --dry-run`
WHEN:
  `rmt-cli systems purge -qb 2026-01-01 --no-confirmation`
THEN:
  the run has the stderr and the exit_code of
  `rmt-cli systems purge --quiet --before 2026-01-01 --no-confirmation`
WHEN:
  `rmt-cli clean packages -nx`
THEN:
  stderr is:
    `ERROR: "rmt-cli clean packages" was called with arguments ["-x"]`
    `Usage: "rmt-cli clean packages"`
  exit_code = 1

### EXAMPLE: parse_double_dash_ends_options (of: parse-command-line)
GIVEN:
  the setup
WHEN:
  `rmt-cli products list -- --csv`
THEN:
  stderr is:
    `ERROR: "rmt-cli products list" was called with arguments ["--csv"]`
    `Usage: "rmt-cli products list"`
  exit_code = 1

### EXAMPLE: parse_mirror_default_command (of: parse-command-line)
GIVEN:
  the setup
WHEN:
  `rmt-cli mirror 1234`
THEN:
  stderr is:
    `ERROR: "rmt-cli mirror all" was called with arguments ["1234"]`
    `Usage: "rmt-cli mirror all"`
  exit_code = 1

### EXAMPLE: parse_option_without_value (of: parse-command-line)
GIVEN:
  the setup
WHEN:
  `rmt-cli systems list -l`
THEN:
  stderr contains `No value provided for option '--limit'`
  exit_code = 1

### EXAMPLE: parse_bad_number (of: parse-command-line)
GIVEN:
  the setup
WHEN:
  `rmt-cli systems list --limit abc`
THEN:
  stderr contains `Expected numeric value for '--limit'; got "abc"`
  exit_code = 1

### EXAMPLE: startup_without_database_settings (of: start-up)
GIVEN:
  `T/etc/rmt.conf` has no key `database`
WHEN:
  `rmt-cli version`
THEN:
  stderr is:
    `Error loading database config.`
    `Please make sure that /etc/rmt.conf is readable by the rmt process and has your database configured.`
  exit_code = 1
  stdout is empty

### EXAMPLE: startup_mirror_directory_not_writable (of: start-up)
GIVEN:
  the user cannot write to `M`
WHEN:
  `rmt-cli products list`
THEN:
  stderr is:
    `Mirroring base directory (T/usr/share/rmt/public/repo) is not writable by user 'tester'`
    `Run as root or adjust the permissions.`
  exit_code = 1

### EXAMPLE: startup_test_root (of: start-up)
GIVEN:
  the setup
WHEN:
  `rmt-cli mirror repository 2000`
THEN:
  exit_code = 0
  rmt-cli wrote files below `T` only

### EXAMPLE: startup_test_root_ignored_for_root (of: start-up)
GIVEN:
  the process starts as the user root, on a host with the user `_rmt`
  and the group `nginx`
  `RMT_TEST_ROOT` is `T`, and `T/etc/rmt.conf` has no key `database`
  the file `/etc/rmt.conf` of the host has the settings of the test
  database
WHEN:
  `rmt-cli version`
THEN:
  exit_code = 0
  stdout is the Version of this specification

### EXAMPLE: startup_sigterm_during_mirror (of: start-up)
GIVEN:
  the test server sends no answer for
  `/test/server/15.6/x86_64/update/x86_64/alpha-1.0-1.x86_64.rpm` before
  the process ended
WHEN:
  `rmt-cli mirror repository 2000` runs, and the process gets the signal
  SIGTERM after the test server got the request for that file
THEN:
  the process ends by the signal SIGTERM
  stderr is empty
  the directory `R200/.tmp_metadata` does not exist
  a run of `rmt-cli mirror repository 2000` right after it has the
  exit_code 0

### EXAMPLE: startup_sigint_during_mirror (of: start-up)
GIVEN:
  the test server sends no answer for
  `/test/server/15.6/x86_64/update/x86_64/alpha-1.0-1.x86_64.rpm` before
  the process ended
WHEN:
  `rmt-cli mirror repository 2000` runs, and the process gets the signal
  SIGINT after the test server got the request for that file
THEN:
  the error is interrupted
  stderr is:
    an empty line
    `Interrupted! You might need to rerun this command to have a consistent state.`
  exit_code = 1
  the directory `R200/.tmp_metadata` does not exist

### EXAMPLE: startup_language_before_configuration (of: start-up)
GIVEN:
  `LANG` is `de_DE.UTF-8`
  `T/etc/rmt.conf` has the two lines `- a` and `- b`
WHEN:
  `rmt-cli version`
THEN:
  stderr contains `Die Konfigurationsdatei /etc/rmt.conf ist keine YAML-Zuordnung.`
  exit_code = 1

### EXAMPLE: language_from_lang (of: select-language)
GIVEN:
  `LANG` is `de_DE.UTF-8`
WHEN:
  `rmt-cli products list --name Nothing`
THEN:
  exit_code = 0
  stderr is `Keine übereinstimmenden Produkte in der Datenbank gefunden.`
  stdout is `Standardmäßig werden nur aktivierte Produkte angezeigt. Verwenden Sie die Option '--all', um alle Produkte anzuzeigen.`

### EXAMPLE: language_from_lc_ctype (of: select-language)
GIVEN:
  `LANG` is not set
  `LC_CTYPE` is `fr_FR.UTF-8`
WHEN:
  `rmt-cli repos enable`
THEN:
  stderr contains `Aucun ID de dépôt fourni`
  exit_code = 1

### EXAMPLE: language_empty_lang_hides_lc_ctype (of: select-language)
GIVEN:
  `LANG` is set, and its value is empty
  `LC_CTYPE` is `de_DE.UTF-8`
WHEN:
  `rmt-cli repos enable`
THEN:
  stderr contains `No repository IDs supplied`
  exit_code = 1

### EXAMPLE: language_names_and_first_two_letters (of: select-language)
GIVEN:
  the setup
WHEN:
  `rmt-cli repos enable` runs once for each value of `LANG` in the
  table below
THEN:
  each run has the exit_code 1
  stderr of each run contains the text of its row

| `LANG` | Text in stderr |
|---|---|
| `de_AT.UTF-8` | `Keine Repository-IDs angegeben` |
| `deutsch` | `Keine Repository-IDs angegeben` |
| `french` | `Aucun ID de dépôt fourni` |
| `es_419` | `No se ha proporcionado ningún ID de repositorio` |
| `pt_BR.UTF-8` | `Nenhum ID de repositório fornecido` |
| `ja_JP.eucJP` | `リポジトリ ID が指定されていません` |
| `zh_CN.GB18030` | `未提供储存库 ID` |

### EXAMPLE: language_without_catalog_is_english (of: select-language)
GIVEN:
  the setup
WHEN:
  `rmt-cli repos enable` runs once for each of these values of `LANG`:
  `en_US.UTF-8`, `pt_PT.UTF-8`, `zh_TW.UTF-8`, `german`, `DE`, `C.UTF-8`
  and `POSIX`
THEN:
  stderr of each run contains `No repository IDs supplied`
  each run has the exit_code 1

### EXAMPLE: configuration_mirror_sources (of: load-configuration)
GIVEN:
  `T/etc/rmt.conf` has `mirroring.mirror_src: true`
WHEN:
  `rmt-cli mirror repository 2000`
THEN:
  exit_code = 0
  the file `R200/src/alpha-1.0-1.src.rpm` exists
  stdout has `<6>INFO: ESC[32mTotal transferred files: 4ESC[0m`

### EXAMPLE: configuration_sqlite_engine (of: load-configuration)
GIVEN:
  `T/etc/rmt.conf` has `adapter: sqlite3` and `database: T/db/rmt.sqlite3`
  that file has the test database
WHEN:
  `rmt-cli repos custom list`
THEN:
  exit_code = 0
  stdout is the table of the example repos_custom_list_table

### EXAMPLE: configuration_unknown_adapter (of: load-configuration)
GIVEN:
  `T/etc/rmt.conf` has `adapter: oracle` in the section `database`
WHEN:
  `rmt-cli version`
THEN:
  stderr contains `Unknown database adapter oracle. Use mysql2, postgresql or sqlite3.`
  exit_code = 1
  stdout is empty

### EXAMPLE: configuration_sqlite_relative_path (of: load-configuration)
GIVEN:
  `T/etc/rmt.conf` has `adapter: sqlite3` and `database: rmt.sqlite3`
WHEN:
  `rmt-cli version`
THEN:
  stderr contains `The database file rmt.sqlite3 is not an absolute path.`
  exit_code = 1

### EXAMPLE: configuration_bad_port (of: load-configuration)
GIVEN:
  `T/etc/rmt.conf` has `adapter: mysql2` and `port: mysql` in the
  section `database`
WHEN:
  `rmt-cli version`
THEN:
  stderr contains `The database port mysql is not a number from 1 to 65535.`
  exit_code = 1
  stdout is empty

### EXAMPLE: configuration_mariadb_socket (of: load-configuration)
GIVEN:
  a MariaDB server with the test database. It has the socket file
  `T/run/mysql.sock` and listens on no TCP port.
  `T/etc/rmt.conf` has `adapter: mysql2`, `host: localhost` and
  `socket: T/run/mysql.sock`
WHEN:
  `rmt-cli repos custom list`
THEN:
  exit_code = 0
  stdout is the table of the example repos_custom_list_table

### EXAMPLE: configuration_postgresql_port (of: load-configuration)
GIVEN:
  a PostgreSQL server with the test database. It listens on
  `127.0.0.1` at the port 5433.
  `T/etc/rmt.conf` has `adapter: postgresql`, `host: 127.0.0.1` and
  `port: 5433`
WHEN:
  `rmt-cli repos custom list`
THEN:
  exit_code = 0
  stdout is the table of the example repos_custom_list_table

### EXAMPLE: configuration_not_a_mapping (of: load-configuration)
GIVEN:
  `T/etc/rmt.conf` has the two lines `- a` and `- b`
WHEN:
  `rmt-cli version`
THEN:
  stderr contains `The configuration file /etc/rmt.conf is not a YAML mapping.`
  exit_code = 1

### EXAMPLE: lock_with_sqlite_is_busy (of: run-locked)
GIVEN:
  the database engine is SQLite 3
  another process has an exclusive lock on the file `T/db/rmt.sqlite3.lock`
WHEN:
  `rmt-cli mirror repository 2000`
THEN:
  stderr contains `Another instance of this command is already running. Terminate the other instance or wait for it to finish.`
  exit_code = 1
  `M` is empty

### EXAMPLE: lock_is_busy (of: run-locked)
GIVEN:
  another process has the command lock `rmt-cli` of the test database
WHEN:
  `rmt-cli sync`
THEN:
  stderr contains `Another instance of this command is already running. Terminate the other instance or wait for it to finish.`
  exit_code = 1
  the test server got no request

### EXAMPLE: lock_is_released_after_error (of: run-locked)
GIVEN:
  the test database, on each of the three engines
  `rmt-cli mirror repository 4711` ran before and ended with the exit code 1
WHEN:
  `rmt-cli mirror repository 2000`
THEN:
  exit_code = 0

### EXAMPLE: sqlite_database_file_missing (of: report-failure)
GIVEN:
  `T/etc/rmt.conf` has `adapter: sqlite3` and `database: T/db/none.sqlite3`
  the file `T/db/none.sqlite3` does not exist
WHEN:
  `rmt-cli products list`
THEN:
  stderr contains `The RMT database has not yet been initialized. Run 'systemctl start rmt-server-migration.service' to set up the database.`
  exit_code = 2
  the file `T/db/none.sqlite3` does not exist

### EXAMPLE: sqlite_database_file_not_readable (of: report-failure)
GIVEN:
  the database engine is SQLite 3
  the user cannot read the file `T/db/rmt.sqlite3`
WHEN:
  `rmt-cli products list`
THEN:
  stderr contains `Cannot open the database file 'T/db/rmt.sqlite3'. Make sure that the user 'tester' can read and write it.`
  exit_code = 2

### EXAMPLE: database_server_down (of: report-failure)
GIVEN:
  the database server does not run
WHEN:
  `rmt-cli products list`
THEN:
  stderr contains `Cannot connect to database server. Make sure it is running and its credentials are configured in '/etc/rmt.conf'.`
  exit_code = 2

### EXAMPLE: database_wrong_password (of: report-failure)
GIVEN:
  `T/etc/rmt.conf` has a wrong `database.password`
WHEN:
  `rmt-cli repos list`
THEN:
  stderr contains `Cannot connect to database server. Ensure its credentials are correctly configured in '/etc/rmt.conf' or configure RMT with YaST ('yast2 rmt').`
  exit_code = 2

### EXAMPLE: database_not_created (of: report-failure)
GIVEN:
  the database server has no database with the name of `database.database`
WHEN:
  `rmt-cli systems list`
THEN:
  stderr contains `The RMT database has not yet been initialized. Run 'systemctl start rmt-server-migration.service' to set up the database.`
  exit_code = 2

### EXAMPLE: text_from_catalog_of_rmt (of: message-text)
GIVEN:
  `LANG` is `ja_JP.UTF-8`
WHEN:
  `rmt-cli products show 999`
THEN:
  stdout is `ID 999 の製品が見つかりません。`
  exit_code = 0

### EXAMPLE: text_from_additions_file_first (of: message-text)
GIVEN:
  `LANG` is `de_DE.UTF-8`
WHEN:
  `rmt-cli repos enable 4711`
THEN:
  stderr is:
    `Repository mit ID 4711 nicht gefunden.`
    `Repository 4711 konnte nicht gefunden werden und wurde nicht aktiviert.`
  exit_code = 1
  the first line is from `rmt-additions.po`, and the second from `rmt.po`

### EXAMPLE: text_without_additions_file (of: message-text)
GIVEN:
  `LANG` is `de_DE.UTF-8`
  the file `T/usr/share/rmt/locale/de/rmt-additions.po` does not exist
WHEN:
  `rmt-cli repos enable 4711`
THEN:
  stderr is:
    `Produkt mit ID 4711 nicht gefunden.`
    `Repository 4711 konnte nicht gefunden werden und wurde nicht aktiviert.`
  exit_code = 1
  both lines are from `rmt.po`

### EXAMPLE: text_with_placeholder_that_the_message_does_not_have (of: message-text)
GIVEN:
  `LANG` is `de_DE.UTF-8`
  the file `T/usr/share/rmt/locale/de/rmt-additions.po` does not exist
WHEN:
  `rmt-cli repos custom add http://127.0.0.1:8100/x/ Other --id my-tools`
THEN:
  stderr is:
    `ESC[31mA repository by the ID my-tools already exists.ESC[0m`
    `Das benutzerdefinierte Repository konnte nicht hinzugefügt werden.`
  exit_code = 1
  the first message is in English, because its entry in `rmt.po` has the
    placeholder `%{url}`

### EXAMPLE: text_of_corrected_entry (of: message-text)
GIVEN:
  `LANG` is `de_DE.UTF-8`
WHEN:
  `rmt-cli repos custom add http://127.0.0.1:8100/x/ Other --id my-tools`
THEN:
  stderr is:
    `ESC[31mEin Repository mit ID my-tools ist bereits vorhanden.ESC[0m`
    `Das benutzerdefinierte Repository konnte nicht hinzugefügt werden.`
  exit_code = 1

### EXAMPLE: text_with_number (of: message-text)
GIVEN:
  the setup
WHEN:
  `rmt-cli repos enable 4711,4712` with `LANG` set to `de_DE.UTF-8`
THEN:
  the last line of stderr is `Repositorys 4711, 4712 konnten nicht gefunden werden und wurden nicht aktiviert.`
  exit_code = 1
WHEN:
  `rmt-cli repos enable 4711,4712` with `LANG` set to `ja_JP.UTF-8`
THEN:
  the last line of stderr is `リポジトリ 4711, 4712 が見つからなかったため、有効化されていません。`
WHEN:
  `rmt-cli repos enable 4711` with `LANG` set to `ja_JP.UTF-8`
THEN:
  the last line of stderr is `リポジトリ 4711 が見つからなかったため、有効化されていません。`

### EXAMPLE: text_with_number_zero_in_french (of: message-text)
GIVEN:
  `LANG` is `fr_FR.UTF-8`
  `rmt-cli mirror repository 2000` ran before
  the file `R200/x86_64/old-0.9-1.x86_64.rpm` exists with 300 bytes and a
    modification time of 3 days ago, and no DownloadedFile row has its path
WHEN:
  `rmt-cli clean packages --non-interactive --dry-run`
THEN:
  exit_code = 0
  stdout has `RMT a trouvé des fichiers repomd.xml : 1 fichier.`
  stdout has `1 fichier nettoyé(s) (300 Bytes), 0 entrée de base de données.`
WHEN:
  the same command with `LANG` not set
THEN:
  stdout has `Cleaned 1 file (300 Bytes), 0 database entries.`

### EXAMPLE: text_with_messages_as_values (of: message-text)
GIVEN:
  `LANG` is `de_DE.UTF-8`
WHEN:
  `rmt-cli products show SLES/15.6/x86_64`
THEN:
  exit_code = 0
  stdout is:
    `Produkt: Test Server 15 SP6 x86_64 (ID: 100)`
    `Beschreibung: Test product`
    `Repositorys:`
    `* Test-Server-15.6-Updates (id: 2000) (Obligatorisch, aktiviert, um 2026-12-01 03:00:00 UTC gespiegelt)`
    `* Test-Server-15.6-Installer-Updates (id: 2001) (Nicht obligatorisch, aktiviert, um 2026-12-01 03:00:00 UTC gespiegelt)`

### EXAMPLE: text_of_log_lines (of: message-text)
GIVEN:
  `LANG` is `de_DE.UTF-8`
WHEN:
  `rmt-cli mirror repository 2000 --debug`
THEN:
  exit_code = 0
  line 1 of stdout is `<6>INFO: RMT-Version ` followed by the Version of
    this specification
  stdout has a line that starts with `<6>INFO: Repository Test-Server-15.6-Updates wird in ` and ends with ` gespiegelt`
  stdout has `<7>DEBUG: Metadatendateien werden gespiegelt`
  stdout has `<6>INFO: Repository-Metadatensignaturen fehlen`
  stdout has a line that starts with `<7>DEBUG: HTTP request for: `
  stdout ends with these lines:
    `<6>INFO: ESC[32mGespiegelte Repositorien insgesamt: 1ESC[0m`
    `<6>INFO: ESC[32mInsgesamt übertragene Dateien: 3ESC[0m`
    `<6>INFO: ESC[32mInsgesamt übertragene Dateigröße: 1.95 KBESC[0m`
    `<6>INFO: ESC[32mGesamte Spiegelungszeit: 00:00:00ESC[0m`
    `<6>INFO: ESC[32mSpiegeln abgeschlossen.ESC[0m`

### EXAMPLE: text_of_fuzzy_entry_is_not_used (of: message-text)
GIVEN:
  `LANG` is `de_DE.UTF-8`
  the file `T/usr/share/rmt/locale/de/rmt-additions.po` does not exist
WHEN:
  `rmt-cli mirror repository 2000 --debug`
THEN:
  exit_code = 0
  stdout has `<7>DEBUG: Mirroring metadata files`
  stdout has `<6>INFO: Repository-Metadatensignaturen fehlen`
  line 1 of stdout is `<6>INFO: RMT version ` followed by the Version of
    this specification

### EXAMPLE: text_in_help (of: message-text)
GIVEN:
  `LANG` is `fr_FR.UTF-8`
WHEN:
  `rmt-cli repos help enable`
THEN:
  exit_code = 0
  line 1 of stdout is `Syntaxe :`
  line 2 of stdout is `  rmt-cli repos enable IDS`
  stdout has the line `Description :`
  stdout has the line `  Activer la mise en miroir de dépôts selon une liste d'ID de dépôts`
  stdout has the line `  Exemples :`
  stdout has the line `  $ rmt-cli repos enable 2526 3263`
WHEN:
  `rmt-cli products help show`
THEN:
  stdout has the line `  Affiche le produit avec tous ses dépôts et leurs attributs.`
  stdout has the line `  Exemples:`
WHEN:
  `rmt-cli systems help list`
THEN:
  stdout has a line that ends with `# Nombre de systèmes à afficher`
  stdout has a line that ends with `# Valeur par défaut : 20`

### EXAMPLE: text_of_long_description_with_line_breaks (of: message-text)
GIVEN:
  `LANG` is `de_DE.UTF-8`
WHEN:
  `rmt-cli clean help packages`
THEN:
  exit_code = 0
  stdout has the line `  Bereinigen Sie hängengebliebene Paketdateien anhand der aktuellen Metadaten des Repositorys.`
  stdout has the line `  Dieser Befehl durchsucht das Spiegelverzeichnis nach repomd.xml-Dateien, analysiert Metadatendateien und vergleicht ihren Inhalt mit Dateien auf der Festplatte. Dateien, die nicht in den Metadaten aufgeführt und mindestens 2 Tage alt sind, werden als hängengebliebene Dateien betrachtet.`
  stdout has the line `  Dann werden alle nicht mehr benötigten Dateien von der Festplatte entfernt und die entsprechenden Datenbankeinträge gelöscht.`

### EXAMPLE: text_without_catalog_files (of: message-text)
GIVEN:
  `LANG` is `de_DE.UTF-8`
  the directory `T/usr/share/rmt/locale` does not exist
WHEN:
  `rmt-cli repos enable 4711`
THEN:
  stderr is:
    `Repository by ID 4711 not found.`
    `Repository by ID 4711 could not be found and was not enabled.`
  exit_code = 1

### EXAMPLE: text_with_broken_catalog_file (of: message-text)
GIVEN:
  `LANG` is `de_DE.UTF-8`
  the file `T/usr/share/rmt/locale/de/rmt-additions.po` has the one line
    `msgid "Repository by ID %{id} not found.`, without the second double quote
WHEN:
  `rmt-cli repos enable 4711`
THEN:
  stderr is:
    `Produkt mit ID 4711 nicht gefunden.`
    `Repository 4711 konnte nicht gefunden werden und wurde nicht aktiviert.`
  exit_code = 1
  rmt-cli writes nothing about the catalog file

### EXAMPLE: text_is_utf8_for_every_character_set (of: message-text)
GIVEN:
  the setup
WHEN:
  `rmt-cli products show 999` runs with `LANG` set to `ja_JP.eucJP`,
  and again with `LANG` set to `ja_JP.UTF-8`
THEN:
  the two runs write the same bytes to stdout
  stdout is the UTF-8 form of `ID 999 の製品が見つかりません。` and a line break

### EXAMPLE: log_journal_format (of: write-log)
GIVEN:
  the test server has the test SCC data
WHEN:
  `rmt-cli sync`
THEN:
  line 1 of stdout is `<6>INFO: RMT version ` followed by the Version of
    this specification
  line 2 of stdout is `<6>INFO: Downloading data from SCC`
  no line of stdout starts with `<7>`

### EXAMPLE: log_terminal_format_with_debug (of: write-log)
GIVEN:
  the test server has the test SCC data
  `LOG_TO_JOURNALD` is not set
WHEN:
  `rmt-cli sync -d`
THEN:
  line 1 of stdout starts with `I, [` and ends with `]  INFO -- : Downloading data from SCC`
  stdout has a line that ends with `] DEBUG -- : Adding/Updating product TestOS/1.0/x86_64`
  no line of stdout has `RMT version`

### EXAMPLE: table_with_cells_of_two_lines (of: render-table)
GIVEN:
  the setup
WHEN:
  `rmt-cli products list --name Server`
THEN:
  exit_code = 0
  stdout is:
    `+-----+------------------+---------+--------+---------+-------------------------+`
    `| ID  | Product          | Version | Arch   | Mirror? | Last mirrored           |`
    `+-----+------------------+---------+--------+---------+-------------------------+`
    `| 100 | Test Server      | 15 SP6  | x86_64 | Mirror  | 2026-12-01 03:00:00 UTC |`
    `|     | SLES/15.6/x86_64 |         |        |         |                         |`
    `| 110 | Test Server      | 15 SP7  | x86_64 | Mirror  | 2026-12-01 03:00:00 UTC |`
    `|     | SLES/15.7/x86_64 |         |        |         |                         |`
    `+-----+------------------+---------+--------+---------+-------------------------+`
    `Only enabled products are shown by default. Use the '--all' option to see all products.`

### EXAMPLE: table_with_wide_characters (of: render-table)
GIVEN:
  `LANG` is `ja_JP.UTF-8`
WHEN:
  `rmt-cli repos custom list`
THEN:
  exit_code = 0
  stdout is:
    `+----------+----------+------------------------------+--------------------+-----------------------+--------------------+`
    `| ID       | 名前     | URL                          | 必須ですか?        | ミラーリングしますか? | 前回のミラーリング |`
    `+----------+----------+------------------------------+--------------------+-----------------------+--------------------+`
    `| my-tools | My Tools | http://127.0.0.1:8100/tools/ | 必須ではありません | ミラーリング          |                    |`
    `+----------+----------+------------------------------+--------------------+-----------------------+--------------------+`
  every line has the display width 120
  `必須ですか?` has the display width 11, and 7 spaces follow it in its cell

### EXAMPLE: csv_with_line_break_and_empty_text (of: render-csv)
GIVEN:
  the setup
WHEN:
  `rmt-cli systems list --all --csv`
THEN:
  exit_code = 0
  stdout is the block below

```
Login,Hostname,Registration time,Last seen,Products
SCC_s2,host2,2026-11-01 08:00:00 UTC,2026-08-01 09:00:00 UTC,""
SCC_s1,host1,2026-11-01 08:00:00 UTC,2026-12-20 09:00:00 UTC,"SLES/15.6/x86_64
(Regcode: CODE-TS) sle-module-basesystem/15.6/x86_64"
```

### EXAMPLE: find_products_without_arch (of: find-products)
GIVEN:
  the setup
WHEN:
  `rmt-cli products show SLES/15.6`
THEN:
  the first line of stdout is `Product: Test Server 15 SP6 x86_64 (ID: 100)`

### EXAMPLE: find_products_unknown_target (of: find-products)
GIVEN:
  the setup
WHEN:
  `rmt-cli products show SLES/99`
THEN:
  find-products ends with the error no_such_target
  stdout is `No product found for target SLES/99.`

### EXAMPLE: find_repository_by_row_id (of: find-repository)
GIVEN:
  the setup
WHEN:
  `rmt-cli repos custom attach 230 100`
THEN:
  exit_code = 0
  a RepositoryService row exists for the Repository 230 and the Service 100

### EXAMPLE: find_repository_rejects_scc_repository (of: find-repository)
GIVEN:
  the setup
WHEN:
  `rmt-cli repos custom disable 2000`
THEN:
  stderr contains `Repository by ID 2000 not found.`
  exit_code = 1
  the Repository 200 has mirroring_enabled true

### EXAMPLE: scc_request_reads_all_pages (of: scc-request)
GIVEN:
  the test server has the test SCC data
  it answers the subscription list for `page=1` with the Subscription 9
    and the header `Link: <http://127.0.0.1:8100/connect/organizations/subscriptions?page=2>; rel="next"`
  it answers `page=2` with a Subscription 10 and without the header `Link`
WHEN:
  `rmt-cli sync`
THEN:
  exit_code = 0
  the Subscriptions 9 and 10 exist
  every request to SCC had the header `Accept: application/vnd.scc.suse.com.v4+json`,
    the Basic credentials `user1` and `pass1`, and the header `RMT` with
    the content of `T/var/lib/rmt/system_uuid`

### EXAMPLE: scc_request_server_error (of: scc-request)
GIVEN:
  the test server answers `/connect/organizations/products` with the
    status 500 and the body `boom`
WHEN:
  `rmt-cli sync`
THEN:
  exit_code = 1
  stderr is the block below

```
SCC API request failed. Error details:
Request URL: http://127.0.0.1:8100/connect/organizations/products?page=1
Response code: 500
Return code: ok
Response body:
boom
```

### EXAMPLE: scc_request_bad_host (of: scc-request)
GIVEN:
  `T/etc/rmt.conf` has `scc.host: scc.example.com`
WHEN:
  `rmt-cli sync`
THEN:
  stdout has `<3>ERROR: Encountered an error validating scc.example.com. Be sure to add http/https if it's an absolute url, i.e IP Address`
  exit_code = 1

### EXAMPLE: store_keeps_mirroring_mark (of: store-scc-data)
GIVEN:
  the test server has the test SCC data
  `rmt-cli sync` ran before, and then `rmt-cli repos enable 3000`
WHEN:
  `rmt-cli sync`
THEN:
  exit_code = 0
  the Repository with the scc_id 3000 has mirroring_enabled true
  one ProductExtension row exists for the root product 300

### EXAMPLE: store_unknown_repository (of: store-scc-data)
GIVEN:
  the test server has the test SCC data, and its repository list has a
    second SccRepository with the id 3999
WHEN:
  `rmt-cli sync`
THEN:
  stderr contains `SCC repository 3999 is not in the database.`
  exit_code = 1

### EXAMPLE: mirror_not_marked_repository (of: mirror-repositories)
GIVEN:
  the setup
WHEN:
  `rmt-cli mirror repository 2003`
THEN:
  stdout has `<4>WARN: ESC[31mMirroring of repository with ID 2003 is not enabled.ESC[0m`
  exit_code = 1

### EXAMPLE: mirror_skips_redirected_repository (of: mirror-repositories)
GIVEN:
  `T/etc/rmt.conf` has `mirroring.redirect_repo_hosts: ["127.0.0.1"]`
WHEN:
  `rmt-cli mirror repository 2000`
THEN:
  exit_code = 0
  stdout has `<6>INFO: Skipping mirroring of redirected repository: Test-Server-15.6-Updates`
  `M` is empty
  the Repository 200 has the last_mirrored_at 2026-12-01T03:00:00Z

### EXAMPLE: mirror_option_conflict (of: mirror-repositories)
GIVEN:
  the setup
WHEN:
  `rmt-cli mirror all --verify-checksums --no-revalidate`
THEN:
  stderr contains `Cannot combine --no-revalidate with --verify-checksums because checksum verification requires repodata revalidation.`
  exit_code = 1
  `M` is empty

### EXAMPLE: finish_with_unpublished_product (of: finish-mirroring)
GIVEN:
  a Product 120 exists: SLES, 16.0, x86_64, base, release_stage `beta`,
    with a Service 120
  a Repository 220 exists for the Service 120, with the scc_id 2020, the
    name `Test-Server-16.0-Updates`, the local_path
    `/test/server/16.0/x86_64/update/` and mirroring_enabled true
WHEN:
  `rmt-cli mirror product 120 --do-not-raise-unpublished`
THEN:
  stdout has `<4>WARN: ESC[31mRepository 'Test-Server-16.0-Updates' (2020): Unknown repository type.ESC[0m`
  stdout has `<4>WARN: ESC[33mMirroring completed with errors.ESC[0m`
  exit_code = 0

### EXAMPLE: finish_with_released_product (of: finish-mirroring)
GIVEN:
  the setup
WHEN:
  `rmt-cli mirror repository 2001 --do-not-raise-unpublished`
THEN:
  stdout has `<4>WARN: ESC[31mThe following errors occurred while mirroring:ESC[0m`
  stderr contains `The command exited with errors.`
  exit_code = 1

### EXAMPLE: mirror_unknown_repository_type (of: mirror-one-repository)
GIVEN:
  the setup
WHEN:
  `rmt-cli mirror repository 2001`
THEN:
  stdout has `<4>WARN: ESC[31mRepository 'Test-Server-15.6-Installer-Updates' (2001): Unknown repository type.ESC[0m`
  exit_code = 1
  the Repository 201 has the last_mirrored_at 2026-12-01T03:00:00Z

### EXAMPLE: mirror_access_denied (of: mirror-one-repository)
GIVEN:
  the test server answers every request below `/test/server/15.7/` with the status 403
WHEN:
  `rmt-cli mirror repository 2010`
THEN:
  stdout has `<4>WARN: ESC[31mRepository 'Test-Server-15.7-Updates' (2010): Access denied, please check your subscriptions.ESC[0m`
  exit_code = 1

### EXAMPLE: repomd_second_run_downloads_nothing (of: mirror-repomd)
GIVEN:
  `rmt-cli mirror repository 2000` ran before
WHEN:
  `rmt-cli mirror repository 2000`
THEN:
  exit_code = 0
  stdout has `<6>INFO: RIGHT-ARROW repomd.xml`
  stdout has `<6>INFO: ESC[32mTotal transferred files: 0ESC[0m`
  stdout has `<6>INFO: ESC[32mTotal transferred file size: 0 BytesESC[0m`
  the test server got no GET request for `alpha-1.0-1.x86_64.rpm`

### EXAMPLE: repomd_package_with_wrong_checksum (of: mirror-repomd)
GIVEN:
  the test server sends other content for `x86_64/alpha-1.0-1.x86_64.rpm`
    than `primary.xml.gz` names
WHEN:
  `rmt-cli mirror repository 2000`
THEN:
  the test server got 5 GET requests for the package
  stdout has `<4>WARN: TIMES alpha-1.0-1.x86_64.rpm - Checksum doesn't match`
  stdout has `<4>WARN: ESC[31mRepository 'Test-Server-15.6-Updates' (2000): Error while mirroring repository: Error while mirroring packages: Failed to download 1 files.ESC[0m`
  exit_code = 1
  the directory `R200/repodata` does not exist
  the file `R200/x86_64/alpha-1.0-1.x86_64.rpm` does not exist

### EXAMPLE: debian_repository (of: mirror-debian)
GIVEN:
  a custom Repository exists with the friendly_id `my-deb`, the name
    `My Deb`, the external_url `http://127.0.0.1:8100/deb/`, the
    local_path `/deb/` and mirroring_enabled true
  the test server has `/deb/Release`, which names `Packages.gz` after the
    line `SHA256:`, and `/deb/Packages.gz` with one block for
    `pool/b_1.0_amd64.deb`, and that file
WHEN:
  `rmt-cli mirror repository my-deb`
THEN:
  exit_code = 0
  the files `M/deb/Release`, `M/deb/Packages.gz` and
    `M/deb/pool/b_1.0_amd64.deb` exist
  no DownloadedFile row exists for the `.deb` file
  stdout has `<6>INFO: ESC[32mTotal transferred files: 3ESC[0m`

### EXAMPLE: debian_unreadable_package_list (of: mirror-debian)
GIVEN:
  the GIVEN of debian_repository, but `/deb/Packages.gz` has the content
    `broken`, and `Release` names it with the checksum of that content
WHEN:
  `rmt-cli mirror repository my-deb`
THEN:
  stdout has a line that starts with `<4>WARN: ESC[31mRepository 'My Deb' (my-deb): Error while mirroring repository: Could not read '`
  exit_code = 1
  the file `M/deb/Release` does not exist

### EXAMPLE: licenses_of_product_repository (of: mirror-licenses)
GIVEN:
  a custom Repository exists with the friendly_id `my-prod`, the name
    `My Product`, the external_url `http://127.0.0.1:8100/prod/product/`,
    the local_path `/prod/product/` and mirroring_enabled true
  the test server has the four files of the test repository below `/prod/product/`
  the test server has `/prod/product.license/directory.yast` with the
    lines `directory.yast` and `license.txt`, and
    `/prod/product.license/license.txt`
WHEN:
  `rmt-cli mirror repository my-prod`
THEN:
  exit_code = 0
  the files `M/prod/product.license/directory.yast` and
    `M/prod/product.license/license.txt` exist
  the directory `M/prod/product.license/.tmp_license` does not exist

### EXAMPLE: licenses_with_missing_file (of: mirror-licenses)
GIVEN:
  the GIVEN of licenses_of_product_repository, but the test server does
    not have `/prod/product.license/license.txt`
WHEN:
  `rmt-cli mirror repository my-prod`
THEN:
  stdout has `<4>WARN: ESC[31mRepository 'My Product' (my-prod): Error while mirroring repository: Error while mirroring repository: Error while mirroring license files: http://127.0.0.1:8100/prod/product.license/license.txt - request failed with HTTP status code 404, return code 'ok'.ESC[0m`
  exit_code = 1

### EXAMPLE: product_tree_with_default_source (of: mirror-product-tree)
GIVEN:
  only the Repository 200 has mirroring_enabled true
  the test server has the file `/suma/product_tree.json`
WHEN:
  `rmt-cli mirror all`
THEN:
  stdout has `<6>INFO: Mirroring SUSE Manager product tree to T/usr/share/rmt/public/suma/`
  the test server got a GET request for `/suma/product_tree.json`
  no DownloadedFile row exists for `product_tree.json`

### EXAMPLE: product_tree_missing (of: mirror-product-tree)
GIVEN:
  only the Repository 200 has mirroring_enabled true
WHEN:
  `rmt-cli mirror all`
THEN:
  stdout has `<4>WARN: ESC[31mMirroring SUMA product tree failed: Could not mirror SUSE Manager product tree with error: http://127.0.0.1:8100/suma/product_tree.json - request failed with HTTP status code 404, return code 'ok'.ESC[0m`
  exit_code = 1
  the file `R200/x86_64/alpha-1.0-1.x86_64.rpm` exists

### EXAMPLE: download_retries_after_server_error (of: download-files)
GIVEN:
  the test server answers the first GET request for
    `repodata/primary.xml.gz` with the status 500, and the next ones
    with the file
WHEN:
  `rmt-cli mirror repository 2000`
THEN:
  exit_code = 0
  stdout has a line that starts with `<4>WARN: Downloading http://127.0.0.1:8100/test/server/15.6/x86_64/update/repodata/primary.xml.gz failed with`
    and ends with `request failed with HTTP status code 500, return code 'ok'. Retrying 4 more times after 2 seconds`
  the file `R200/repodata/primary.xml.gz` exists

### EXAMPLE: download_does_not_retry_missing_file (of: download-files)
GIVEN:
  the test server does not have `x86_64/alpha-1.0-1.x86_64.rpm`
WHEN:
  `rmt-cli mirror repository 2000`
THEN:
  the test server got one GET request for the package
  stdout has `<4>WARN: TIMES alpha-1.0-1.x86_64.rpm - http://127.0.0.1:8100/test/server/15.6/x86_64/update/x86_64/alpha-1.0-1.x86_64.rpm - request failed with HTTP status code 404, return code 'ok'`
  exit_code = 1

### EXAMPLE: local_file_is_linked_from_other_repository (of: check-local-file)
GIVEN:
  `rmt-cli mirror repository 2000` ran before
  the test server has the four files of the test repository below
    `/test/server/15.7/x86_64/update/` too
WHEN:
  `rmt-cli mirror repository 2010`
THEN:
  exit_code = 0
  stdout has `<6>INFO: LEFT-ARROW alpha-1.0-1.x86_64.rpm`
  `M/test/server/15.7/x86_64/update/x86_64/alpha-1.0-1.x86_64.rpm` and
    `R200/x86_64/alpha-1.0-1.x86_64.rpm` are the same file with two links
  two DownloadedFile rows have the checksum of the package
  the test server got no GET request for the package in this run

### EXAMPLE: local_file_with_wrong_size_is_replaced (of: check-local-file)
GIVEN:
  `rmt-cli mirror repository 2000` ran before
  the file `R200/x86_64/alpha-1.0-1.x86_64.rpm` now has 10 bytes
WHEN:
  `rmt-cli mirror repository 2000`
THEN:
  exit_code = 0
  the file has 1000 bytes
  stdout has `<6>INFO: DOWN-ARROW alpha-1.0-1.x86_64.rpm`

### EXAMPLE: local_file_cannot_be_linked (of: check-local-file)
GIVEN:
  the GIVEN of local_file_is_linked_from_other_repository
  the file system refuses hard links
WHEN:
  `rmt-cli mirror repository 2010`
THEN:
  check-local-file ends with the error hardlink_failed
  stdout has a line that starts with `<4>WARN: ESC[31mRepository 'Test-Server-15.7-Updates' (2010): Error while mirroring repository: Error while mirroring packages: `
  exit_code = 1

### EXAMPLE: signature_is_valid (of: verify-signature)
GIVEN:
  the test server has `repodata/repomd.xml.key` with a public key, and
    `repodata/repomd.xml.asc` with a signature of `repomd.xml` by that key
WHEN:
  `rmt-cli mirror repository 2000`
THEN:
  exit_code = 0
  stdout does not have `Repository metadata signatures are missing`
  the files `R200/repodata/repomd.xml.asc` and `R200/repodata/repomd.xml.key` exist

### EXAMPLE: signature_is_wrong (of: verify-signature)
GIVEN:
  the test server has `repodata/repomd.xml.key` with a public key, and
    `repodata/repomd.xml.asc` with a signature of another file
WHEN:
  `rmt-cli mirror repository 2000`
THEN:
  stdout has a line that starts with `<4>WARN: GPG output: `
  stdout has `<4>WARN: ESC[31mRepository 'Test-Server-15.6-Updates' (2000): Error while mirroring repository: Error while mirroring metadata: GPG signature verification failed.ESC[0m`
  exit_code = 1
  the directory `R200/repodata` does not exist

### EXAMPLE: delete_system_removes_profiles (of: delete-system)
GIVEN:
  a Profile P1 exists, and only the System S2 has a SystemProfile row for it
  a Profile P2 exists, and the Systems S1 and S2 have SystemProfile rows for it
WHEN:
  `rmt-cli systems remove SCC_s2`
THEN:
  exit_code = 0
  the Profile P1 does not exist
  the Profile P2 exists
  no SystemProfile row has the system_id 2

### EXAMPLE: delete_system_fails (of: delete-system)
GIVEN:
  the database rejects the deletion of rows of the table systems
WHEN:
  `rmt-cli systems remove SCC_s2`
THEN:
  stderr contains `System with login SCC_s2 cannot be removed.`
  exit_code = 1
  the System S2 and its rows exist

## DEPENDENCIES

rmt-cli needs these services and programs at run time:

| What | Why |
|---|---|
| the database of the Configuration: on a MariaDB server, on a PostgreSQL server, or an SQLite 3 database file | every command except `version` and `help` |
| the program `gpg`, version 2 | the check of repository signatures |
| SCC, or another host with the same API | `sync`, `export data`, `systems scc-sync` |
| the hosts of the repositories | the `mirror` commands and `export repos` |

The oldest versions of the database engines that must work are MariaDB
11.8, PostgreSQL 17 and SQLite 3.51. They are the versions of SUSE
Linux Enterprise Server 15 SP7 and 16.0 with all updates. An older
version of an engine is not part of the tests. The specification of
rmt-server has the same numbers.

The package of rmt-cli requires the package that has `gpg`. It requires
no database server. The administrator selects the database engine.

This specification names no library. rmt-cli needs these functions:

- a driver for each of the three database engines
- an HTTP client with support for proxies
- a YAML parser, a JSON parser and an XML parser
- the checksums MD5, SHA1, SHA256, SHA384 and SHA512
- the compression formats gzip, bzip2, xz and zstd
- a reader for catalog files in the PO format (see message-text)

The hints for the target language select the libraries. Functions of
the standard library of the language come first.

rmt-server is no dependency of rmt-cli. Both work with the same database
and the same configuration file. Both have the same record types and the
same Configuration type in their TYPES sections. rmt-server creates the
tables.

## DEPLOYMENT

Runtime: one static binary, `rmt-cli`, as a command line tool on Linux.
The package installs it as `/usr/bin/rmt-cli`.

Invocation:

```
rmt-cli [-d|--debug] COMMAND [SUBCOMMAND] [OPTIONS] [ARGUMENTS]
```

The commands and their options are in the tables of parse-command-line.

Files:

| Path | Use |
|---|---|
| /etc/rmt.conf | The configuration file, in YAML. rmt-cli reads it. Its owner is `_rmt`, and its mode is 0640. The specification of rmt-server shows its content after installation. |
| /usr/share/rmt/public/repo | The mirror directory, a link to `/var/lib/rmt/public/repo` |
| /usr/share/rmt/public/suma | The directory of `product_tree.json`, a link to `/var/lib/rmt/public/suma` |
| /var/lib/rmt/system_uuid | The UUID of this installation, for SCC |
| the database file, with SQLite 3 | The path is `database.database` of the Configuration, for example `/var/lib/rmt/rmt.sqlite3`. rmt-cli and rmt-server read and write it. |
| the database file with `.lock` at its end, with SQLite 3 | The file of the command lock. rmt-cli creates it. |
| /etc/zypp/credentials.d/SCCcredentials | The registration of the host itself. rmt-cli reads the login from it. |
| /usr/share/rmt/locale | The catalog directory, with the catalog files of the table below. rmt-cli reads the two files of the language of the run. |

Catalog files. The package installs twelve catalog files, each with the
mode 0644. They are in the directory `files/locale` of the repository
of this specification. A translation copies them and writes none of
them. A file is unchanged when it has the checksum of the table:

| File in `files/locale` | Path on the host | SHA-256 checksum |
|---|---|---|
| de/rmt.po | /usr/share/rmt/locale/de/rmt.po | ac6aaa20941b47167b3fb9ddc9470ea15e9ea7dcbd4395399a1823c860eb6420 |
| de/rmt-additions.po | /usr/share/rmt/locale/de/rmt-additions.po | ee493ebf252beb229e17d5a1c3290a56cf2b1f7cdac24ebf86c3312d9de6a413 |
| es/rmt.po | /usr/share/rmt/locale/es/rmt.po | 8ee7aec03cfeb37502de04929885e97d5a663ecf5ffc5ea4760e5bba7b619697 |
| es/rmt-additions.po | /usr/share/rmt/locale/es/rmt-additions.po | 5a49a19ff932c55cb881ae2f8d0421f805a1360bf613aec566aee6ca8cefda72 |
| fr/rmt.po | /usr/share/rmt/locale/fr/rmt.po | edc3d16abfcb83f9699915685b059644091a05cc37f504c75179786847315c1c |
| fr/rmt-additions.po | /usr/share/rmt/locale/fr/rmt-additions.po | 543caebd6c204392243ad6c44fb28b37fc455b0893e05b630731fa23f06a16fa |
| ja/rmt.po | /usr/share/rmt/locale/ja/rmt.po | f6af5aac642002d8c4f595cea614a4029eaba46ba72c4606a0d5825cd57b6822 |
| ja/rmt-additions.po | /usr/share/rmt/locale/ja/rmt-additions.po | 418f7e8a3b8fe5f5c5a352c1364b0d25bbbe6db1b1591d650ec730df5f34eb14 |
| pt_BR/rmt.po | /usr/share/rmt/locale/pt_BR/rmt.po | 5a16aeabd2000f00fe4e5139ecebd17d24e7cbf3eb6b86ca015f338c240374dd |
| pt_BR/rmt-additions.po | /usr/share/rmt/locale/pt_BR/rmt-additions.po | 5531c693bc24e8d83237ce6a4a0c9031e04921beb113f085e8cdd372a77a7ba1 |
| zh_CN/rmt.po | /usr/share/rmt/locale/zh_CN/rmt.po | 3780f7debefc5b5c9f8d149b8abcd2c77c59f3bd2f52059be52dfe0fe6c2e1f4 |
| zh_CN/rmt-additions.po | /usr/share/rmt/locale/zh_CN/rmt-additions.po | 46be36c3cbf38f42b7bdf8502b4d78b53f8de8b1c174e6cffac86f35a3023e56 |

The six files `rmt.po` are the catalogs of RMT 3.2.0, without a change.
Each has 306 entries. The six files `rmt-additions.po` are new in this
Version. Each has 66 entries for messages that have no usable entry in
`rmt.po`. Together they also have 20 entries that correct an entry of
`rmt.po`: 7 in German, 2 in Spanish, 7 in Brazilian Portuguese, 1 in
Japanese and 3 in Simplified Chinese. A comment line in the file says
what each of these entries corrects. An AI model wrote the files
`rmt-additions.po`, and no native speaker has checked them yet. A
change of a catalog file changes its checksum, so it needs a new
Version of this specification.

The manual page is `rmt-cli.8`, in section 8, as in RMT 3.2.0. The
package installs it in the directory for manual pages of section 8. A
translation writes the page new from this specification, as the
template says, from a source file `rmt-cli.8.md`. It does not copy the
manual page of RMT 3.2.0. The page has the commands with their
descriptions and options from the tables of parse-command-line. It
also has the exit codes, the files and the environment variables of
this section. The page is in English.

The page also has a section with the title `MOVING THE DATABASE`. It
is about the command `rmt-server database-copy` of the server binary
(see the specification of rmt-server). The section has the command
line `rmt-server database-copy from=FILE [config=FILE]` and these steps
for a person:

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

Environment variables:

| Variable | Effect |
|---|---|
| LANG | Selects the language of the messages (see select-language) |
| LC_CTYPE | Selects the language of the messages when LANG is not set |
| LOG_TO_JOURNALD | A value that is not empty selects the journal format of the log (see write-log) |
| RMT_TEST_ROOT | For tests: a directory in front of every absolute path (see start-up). A process that starts as root ignores it. |

Output streams:

| Stream | Content |
|---|---|
| standard output | The results of the commands, and the log |
| standard error | Error messages, and the warnings that the behaviors name |

Exit codes:

| Code | Meaning |
|---|---|
| 0 | The command had no error |
| 1 | A failure, also a wrong command line |
| 2 | The database cannot be used |
| 3 | The SCC credentials are missing or wrong |

User. A run as root changes to the user `_rmt` and the group `nginx`
(see start-up). Another user runs rmt-cli as it is. That user needs read
access to the configuration file and write access to the mirror
directory.

Service units. The names are those of RMT 3.2.0:

| Unit | Command | Timer |
|---|---|---|
| rmt-server-sync.service | `rmt-cli sync` | rmt-server-sync.timer: daily at 01:00, with a random delay of up to 9 hours |
| rmt-server-mirror.service | `rmt-cli mirror` | rmt-server-mirror.timer: daily at 02:00, with a random delay of up to 9 hours |
| rmt-server-systems-scc-sync.service | `rmt-cli systems scc-sync` | rmt-server-systems-scc-sync.timer: daily at 04:00, with a random delay of up to 9 hours |

Each service has the type simple and no restart. It wants
`rmt-server.service` and starts after it. It sets the environment
variables `LOG_TO_JOURNALD=1`, `LANG=en` and `HOME=/var/lib/rmt`. With
`LANG=en`, the log of the services is in English. Each service has the
directives below. The service manager starts the services as root, and
rmt-cli changes the user.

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
```

Declarations for the deployment template cli-tool. rmt-cli is the tool
of an existing product, and its users and their scripts know its command
line. This Version keeps that command line. It conflicts with the
template in the points below:

| Template key | Template | rmt-cli |
|---|---|---|
| CLI-ARG-STYLE | key=value, with bare words and subcommands. The style `--flag` is forbidden for new options. | Subcommands with options in the style `--flag`, as RMT 3.2.0 has them. This Version adds no option. |
| NETWORK-CALLS | forbidden | Requests to SCC and to the hosts of the repositories are the purpose of the tool. |
| EXIT-CODE-ERROR, EXIT-CODE-INVOCATION | 1 for a logical error, 2 for a wrong invocation | 1 for both, 2 for the database, 3 for the SCC credentials, as RMT 3.2.0 has them |
| STREAM-DIAGNOSTICS, STREAM-OUTPUT | diagnostics on standard error, results on standard output | The log, with its warnings, goes to standard output. |
| CONFIG-ENV-VARS | forbidden | LOG_TO_JOURNALD selects the format of the log. LANG, or LC_CTYPE without it, selects the language of the messages. RMT 3.2.0 reads the three variables in the same way, and its units set LOG_TO_JOURNALD and LANG. |
| TEST-INJECTION | one declared environment variable | RMT_TEST_ROOT. A process that starts as root ignores it. |
| PRESET-SYSTEM | systemd-style presets | None. The settings come from the file `/etc/rmt.conf`, which rmt-server reads too. |
| PERSISTENCE | none, or local files | The database of the Configuration. With SQLite 3 it is a local file, which the template supports. With MariaDB and PostgreSQL it is on a database server. |
| RUNTIME-DEPS | none beyond packaged shared libraries | The program `gpg` |
| IDEMPOTENT | the same input gives the same output | True for the commands that only read. The other commands change the database and the mirror directory, and their output has times and counts. |
| SIGNAL-HANDLING | clean exit on SIGTERM and SIGINT | Both signals stop the command, and the cleanup steps run (see start-up). SIGINT: one message, exit code 1. SIGTERM: no message, and the process ends by the signal. RMT 3.2.0 does the same. In both cases a later run does the work again. |
| spec-hash in the output of `--version` | the SHA-256 checksum of the specification is in the version output | The version number alone, as in RMT 3.2.0, because a script can read this line. With `--debug`, a second line has the checksum (see version). |
| man | a manual page in section 1, from `<name>.1.md` | Section 8, from `rmt-cli.8.md`, because RMT 3.2.0 has `rmt-cli.8`. `man 8 rmt-cli` and references to `rmt-cli(8)` still work. |

This specification does not cover these parts of the package of RMT
3.2.0:

- the script for command completion in the shell
- the program `rmt-data-import`
- the catalogs of 13 more languages, which RMT 3.2.0 does not use, and
  its catalog for English, whose entries are all empty
