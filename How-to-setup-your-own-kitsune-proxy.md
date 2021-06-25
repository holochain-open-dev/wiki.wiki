## When do I need a proxy server

You don't need a proxy server if you are trying to connect two nodes that are in the same LAN, or if using the mDNS network mode.

Only use the proxy if using the quic network type and trying to connect over the internet, when your computers don't have a public IP facing the internet.

## Running

You can run this in your local PC, or if you want it to be accessible by the outside world, in a cloud instance.

First, install the `kitsune_p2p_proxy` package:

Choose the git commit with which you have compiled your happ:

```bash
cargo install --git https://github.com/holochain/holochain --rev c5772ba4d67617c4b349aa6a29970b47f4b0e9dc kitsune_p2p_proxy --force
```

Then, generate a certificate:

```bash
kitsune-p2p-tx2-proxy --danger-gen-unenc-cert cert
```

Now you're ready to execute the proxy:

```bash
RUST_LOG=debug kitsune-p2p-tx2-proxy --danger-use-unenc-cert cert -b kitsune-quic://0.0.0.0:22224 &
```

This will create a proxy listening on port `22224`. To point to it, copy the output of this last command and paste it in your holochain `conductor-config.yaml` like this:

```yaml
    network:
        network_type: quic_bootstrap
        bootstrap_service: https://bootstrap-staging.holo.host
        transport_pool:
          - type: quic
            sub_transport:
              type: quic
            proxy_config:
              type: remote_proxy_client
              proxy_url: "kitsune-proxy://CIW6PxKxsPPlcuvUCbMcKwUpaMSmB7kLD8xyyj4mqcw/kitsune-quic/h/165.22.32.11/p/5778/--"
```

or with `hc sandbox` like this:

```bash
hc s g -r=8888 network --bootstrap https://bootstrap-staging.holo.host/ quic -p=kitsune-proxy://CIW6PxKxsPPlcuvUCbMcKwUpaMSmB7kLD8xyyj4mqcw/kitsune-quic/h/52.14.147.62/p/22224/--
```