## Connect to a proxy server

If trying to connect over the internet, for now you'll need to point to a proxy server.

The proxy server allows two nodes to connect to each other through a tunnel created using the proxy. This is needed if your nodes don't have a public IP address facing the internet (eg: they are hidden behind a router).

You can use the one provided by holochain at:

```bash
kitsune-proxy://CIW6PxKxsPPlcuvUCbMcKwUpaMSmB7kLD8xyyj4mqcw/kitsune-quic/h/165.22.32.11/p/5778/--
```

Or you can [setup your own proxy server](https://github.com/holochain-open-dev/wiki/wiki/How-to-setup-your-own-kitsune-proxy) to not depend on their service.

## Point to the bootstrap service

You need the bootstrap service to be able to find other nodes that have the same DNA as you installed.

You can use the bootstrap service hosted at cloudflare provided by holochain:

`https://bootstrap-staging.holo.host
`

## Running from `hc sandbox`

You can run your holochain node from the `hc` CLI like this:

```bash
hc s g -r=8888 network --bootstrap https://bootstrap-staging.holo.host/ quic -p=kitsune-proxy://CIW6PxKxsPPlcuvUCbMcKwUpaMSmB7kLD8xyyj4mqcw/kitsune-quic/h/52.14.147.62/p/22224/--
```

## Running from the `conductor-config.yaml`

Run `holochain` with this configuration in the network section:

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