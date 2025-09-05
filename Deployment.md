# Deployment

Choose your preferred method depending on your environment.

## Basic Architecture (No Network Isolation) ⚙️
Quick setup for demos.

```shell
azd init -t azure/gpt-rag
azd provision
````

## Zero-Trust Architecture (ZTA) 🔒

Enable network isolation:

```shell
azd env set NETWORK_ISOLATION true
azd provision
```

For **post-provision steps** and manual setup, see [Zero Trust Setup](Zero-Trust).