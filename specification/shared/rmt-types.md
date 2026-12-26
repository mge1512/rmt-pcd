# rmt-types

## META
Deployment:   none
Version:      4.18.0
Spec-Schema:  0.4.0
Author:       SUSE LLC
License:      GPL-2.0-or-later
Verification: none
Safety-Level: QM

This file has the types that rmt-server and rmt-cli share. They are the
record types of the database of the Repository Mirroring Tool (RMT),
and the type of its configuration file.

This file is a composition target, with `Deployment: none`. No program
is built from this file alone. The specifications `rmt-server.spec.md`
and `rmt-cli.spec.md` include it with this line in their META section:

```
Includes:     ../shared/rmt-types.md
```

The types of this file are then a part of each of the two
specifications, as the spec composition of PCD defines it. A change of
this file is a change of both specifications.

The origin, the author and the license of this file are those of the
two specifications. Both name the source of RMT 3.2.0 that the types
were derived from.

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
```
