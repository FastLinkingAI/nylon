# nylon

`nylon` is the collection point for **NylonWRT**'s own first-party components. Every project developed and maintained by NylonWRT itself will live here going forward, so they're centralized in one place and easy to modify, rather than scattered around the top-level `nylonWRT` tree.

In the top-level `nylonWRT` repository, `nylon` is itself a git submodule; each component underneath it is then pulled in as its own independent submodule.

## Components currently included

- **NylonWeb** — Vue 3 + FastCGI router management UI, packaged into the final image via the `nylon-web` recipe in `meta-nylon`.

## Convention for adding a new component

1. Add the new component's repository as a git submodule under `nylon`.
2. Update this file, listing the new component and its purpose under "Components currently included".
3. If the component needs to be packaged into the Yocto image, add a corresponding recipe (or `.bbappend`) in `meta-nylon`, and document it in `meta-nylon/README.md` and/or the top-level `README.md`.
