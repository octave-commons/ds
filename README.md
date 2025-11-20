<!-- READMEFLOW:BEGIN -->
# @promethean-os/ds



[TOC]


## Install

```bash
pnpm -w add -D @promethean-os/ds
```

## Quickstart

```ts
// usage example
```

## Commands

- `build`
- `clean`
- `typecheck`
- `test`
- `lint`
- `lisp`
- `coverage`
- `test:markdown`
- `format`

## License

GPL-3.0-only


### Package graph

```mermaid
flowchart LR
  _promethean_os_ds["@promethean-os/ds\n0.0.1"]
  _promethean_os_fs["@promethean-os/fs\n0.0.1"]
  _promethean_os_file_indexer_service["@promethean-os/file-indexer-service\n0.0.1"]
  _promethean_os_fs --> _promethean_os_ds
  _promethean_os_file_indexer_service --> _promethean_os_ds
  classDef focal fill:#fdf6b2,stroke:#222,stroke-width:2px;
  class _promethean_os_ds focal;
```


<!-- READMEFLOW:END -->
