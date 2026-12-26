# rmt-pcd

Specifications of the Repository Mirroring Tool (RMT) in the format of
Post-Coding Development (PCD).

RMT is a registration proxy for the SUSE Customer Center (SCC) and a
mirror for package repositories. The specifications in this repository
describe what RMT does. They name no programming language. The goal is a
new implementation of RMT in Go or in Rust, built from these
specifications.

This repository has specifications only. It has no program code.

## Origin

The specifications were derived from the source of RMT 3.2.0
(https://github.com/SUSE/rmt, commit
5a85cb34d5f528058a390375e5344d982caf683f of 2026-12-22). That commit is
on the branch `main`, 251 commits after the tag `v3.2.0` of 2026-09-29.
Its source has the version number 3.2.0, and its package change log has
the entry `Version 3.3 (unreleased)`. In this repository, `RMT 3.2.0`
means that commit. Each specification lists the points where it differs
from RMT 3.2.0. The license and the author in the META section of each
specification are those of RMT.

## License

This project has the license of RMT 3.2.0, GPL-2.0-or-later. The files
`LICENSE` and `CONTRIBUTORS` are unchanged copies of the files of RMT
3.2.0 at the commit that the section Origin names.

## Content

| Path | Content |
|---|---|
| `specification/rmt-server/rmt-server.spec.md` | The server: registration API, service index, health check, maintenance of the database |
| `specification/rmt-server/CHANGELOG.md` | The versions of that specification |
| `specification/rmt-cli/rmt-cli.spec.md` | The command line tool: SCC data, mirroring, systems, products and repositories |
| `specification/rmt-cli/CHANGELOG.md` | The versions of that specification |
| `specification/shared/rmt-types.md` | The types that both specifications include: the record types of the database and the Configuration type |
| `specification/shared/CHANGELOG.md` | The versions of that file |
| `LICENSE` | The license notice of RMT 3.2.0, unchanged |
| `CONTRIBUTORS` | The list of contributors of RMT 3.2.0, unchanged |
| `files/nginx` | The two configuration files of RMT 3.2.0 for the reverse proxy, unchanged |
| `files/tools` | The two client scripts of RMT 3.2.0, unchanged |
| `files/ansible` | The Ansible playbook of RMT 3.2.0 for the setup on SUSE Linux Enterprise 16, unchanged |
| `files/locale` | The message catalogs of rmt-cli for six languages: the catalogs of RMT 3.2.0, unchanged, and one new file `rmt-additions.po` for each language |

The directory `files` has the files that a translation of the
specifications copies and does not write. The package takes them over
from RMT 3.2.0 without a change, except the six files
`rmt-additions.po`. These six are new. An AI model wrote them, and no
native speaker has checked them yet. DEPLOYMENT of each specification
has the path on the host and the SHA-256 checksum of its files.

Both specifications include the file `specification/shared/rmt-types.md`
with the line `Includes:` in their META section. A specification is
complete together with that file. It does not need the other
specification. A change of the shared types is made in that one file.

## Steps

| Step | Content | State |
|---|---|---|
| 1 | The specifications as derived from RMT 3.2.0, with MariaDB as the database | Version 3.2.0 of both specifications |
| 2 | MariaDB, PostgreSQL or SQLite 3 as the database | Version 4.0.0 of both specifications |
| 3 | The decisions of the maintainer on the open points of step 2, one commit per decision | in work. The changelogs have the current Version. |
| 4 | The public cloud plug-ins of RMT | not started |

The two specifications and the shared types file always have the same
Version. A change of one file also moves the Version of the other two.

## Not covered

- the eight public cloud plug-ins of RMT 3.2.0
- the program `rmt-data-import`
- the catalogs of RMT 3.2.0 for the 13 languages that it does not use
- the script for command completion

## Checks

The specifications are checked with pcd-lint 0.4.0 and pcd-slice 0.1.1
from https://github.com/mge1512/pcd:

```
pcd-lint strict=true specification/rmt-server/rmt-server.spec.md
pcd-slice check spec=specification/rmt-server/rmt-server.spec.md
pcd-lint strict=true specification/rmt-cli/rmt-cli.spec.md
pcd-slice check spec=specification/rmt-cli/rmt-cli.spec.md
```

pcd-lint reads the included file together with each specification. The
shared types file is not a complete specification, so it is not checked
alone. pcd-lint 0.4.0 does not compare the type names of the two files,
because the types are in a code block. No type name is in the shared
file and in a specification.

pcd-slice 0.1.1 does not read an included file. This has two effects:

- `pcd-slice check` prints three findings of the kind `undefined-type`
  for `rmt-cli.spec.md`. The three types are in the shared types file.
  `pcd-slice slice` writes nothing for this specification.
- `pcd-slice check` prints `clean` for `rmt-server.spec.md`. The bundles
  that `pcd-slice slice` writes for it do not have the shared types.
