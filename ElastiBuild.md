# ElastiBuild - Elastic Windows Installer Build Runner

## Feature set
- Discover branches, versions and aliases form Elastic Artifacts API.
- Download and unpack Beats .zip archives.
- Build any beat from downloaded archives.

## Get help:
```shell
C:\src\elastic-stack-installers (master)
$ ./build
ElastiBuild v1.0.0
Copyright (c) 2019, https://elastic.co

Global Flags:

  --help    Shows this help screen as well as help for specific commands


Available Commands:

  build       Build one or more installers
  clean       Clean downloaded .zip, temporary and output files
  discover    Discover Container Id's used for build and fetch commands
  fetch       Download and optionally unpack packages
  show        Show products that we can build
```

Help is available for each command as well:

```shell
C:\src\elastic-stack-installers (master)
$ ./build discover
ElastiBuild v1.0.0
Copyright (c) 2019, https://elastic.co

Global Flags:

  --help    Shows this help screen as well as help for specific commands

DISCOVER Flags:

  --cid               Container Id. One of: Branch, eg. 6.8, 7.x; Version, eg. 6.8.3-SNAPSHOT, 7.4.0; Alias, eg. 6.8, 7.x-SNAPSHOT;
  --oss               (Default: false) Show OSS packages
  --bitness           (Default: x64) Show packages of specific bitness: x86, x64, both
  PRODUCT (pos. 0)    Required. [PRODUCT [PRODUCT [...]]]

Usage Examples:

Discover branches, versions and aliases:
  ./build discover containers

Discover available Winlogbeat packages for alias 6.8:
  ./build discover --cid 6.8 winlogbeat

Discover package names for all supported products in 8.0-SNAPSHOT:
  ./build discover --cid 8.0-SNAPSHOT all
```

## Example

Building x64 winlogbeat and filebeat from 8.0-SNAPSHOT:

```shell
.\build.bat build --cid 8.0-SNAPSHOT winlogbeat filebeat
```
