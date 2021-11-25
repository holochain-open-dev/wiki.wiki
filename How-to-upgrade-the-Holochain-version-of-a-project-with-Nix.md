## Cachix

If you haven't yet, enable cachix with:

```bash
nix-env -iA cachix -f https://cachix.org/api/v1/install
cachix use holochain-ci
```

Read more about holochain and cachix [here](https://github.com/holochain/holochain-nixpkgs#reducing-compile-times-with-cachix).

## Upgrading to the latest holochain release

This guide will show you how to upgrade the holochain version to the **latest released one**.

0. Starting from this `default.nix` file in the the root folder of your project:

```nix
let
  holonixRev = "f3ecb117bdd876b8dcb33ad04984c5da5b2d358c";

  holonixPath = builtins.fetchTarball "https://github.com/holochain/holonix/archive/${holonixRev}.tar.gz";
  holonix = import (holonixPath) {};
  nixpkgs = holonix.pkgs;
in nixpkgs.mkShell {
  inputsFrom = [ holonix.main ];
  packages = [
    # Additional packages go here
  ];
}
```

If you would like to use a specific pre-build holochain version, you can set a `holochainVersionId` here
```nix
# change this line to
  holonix = import (holonixPath) {} 
# this
  holonix = import (holonixPath) {
    holochainVersionId = "v0_0_115";
  } 
```
All available pre-built holochain version can be found [here](https://github.com/holochain/holonix/blob/61955a8fa318cab42cbf6013e52b266f363aaf8b/VERSIONS.md)

1. Get the newest holonix revision:

```bash
git ls-remote https://github.com/holochain/holonix main | grep -oE '[0-9a-z]{40}'
```

This will give some output like this: 

```bash
401b69bdb120c5a4680b03eaa3f95b011e0c5cf1
```

2. Replace the contents of the `holonixRev` variable with the output of the previous command.

3. Re-run `nix-shell` again.

4. Go into the `Cargo.toml` of your zomes and:
  - Upgrade the `hdk` version: see available versions [here](https://crates.io/crates/hdk).
  - Upgrade the `holo_hash` version: see available versions [here](https://crates.io/crates/holo_hash).

That's it! Try to compile your hApp and fix any breaking changes from the HDK in your code.

