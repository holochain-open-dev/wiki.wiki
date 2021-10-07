This assumes that you have a `default.nix` in the root folder of your project, from which you create your development environment.

1. Find the hashes of the new version of Holochain.
  - They should be [here](https://github.com/holochain/holochain-nixpkgs/blob/97b44b90afc6a813f0008a10c420b9a24ccc2d5c/packages/holochain/versions.nix#L29).
  - Copy and paste it from other people's `default.nix` files.
2. In your `default.nix` file, replace the `rev` and hashes contained inside the `holochainVersion` property of the `default.nix` with the ones for the new Holochain version:

```nix
    holochainVersion = {
      rev = "holochain-0.0.109"; // This should be replaced
      sha256 = "1rwss1y8cd52ccd0875pfpbw6v518vcry3hjc1lja69x2g2x12qb"; // This should be replaced
      cargoSha256 = "08a72d7nqpakml657z9vla739cbg8y046av4pwisdgj1ykyzyi60"; // This should be replaced
      bins = {
        holochain = "holochain";
        hc = "hc";
        kitsune-p2p-proxy = "kitsune_p2p/proxy";
      };

      lairKeystoreHashes = {
        sha256 = "12n1h94b1r410lbdg4waj5jsx3rafscnw5qnhz3ky98lkdc1mnl3"; // This should be replaced
        cargoSha256 = "0axr1b2hc0hhik0vrs6sm412cfndk358grfnax9wv4vdpm8bq33m"; // This should be replaced
      };
    };
```

3. Go into the `Cargo.toml` of your zomes and:
  - Upgrade the `hdk` version: see available versions [here](https://crates.io/crates/hdk).
  - Upgrade the `holo_hash` version: see available versions [here](https://crates.io/crates/holo_hash).

That's it! Try to compile your hApp and fix any breaking changes fro the HDK in your code.

## If you can't find the hashes for the new version

You can find out the hashes for the `default.nix` yourself by executing these instructions:

1. Change the `holochainVersion.rev` property to the Holochain release tag in the [main Holochain repository](https://github.com/holochain/holochain/tags) (eg. holochain-0.0.109).
2. Change all the hashes inside the `holochainVersion` property to `0000000000000000000000000000000000000000000000000000`.
3.  Execute `nix-shell`.
4. The `nix-shell` will complain that the hash is incorrect, and provide you with the correct one (labeled as `got` in the output of `nix-shell`).
5. Keep doing step 4 until you get all the correct hashes.