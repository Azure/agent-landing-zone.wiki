## Prerequisites

To deploy this template, you need:
- An Azure subscription.
- An Azure user with **Contributor** and **User Access Admin** permissions.
- Azure Developer CLI ([Install azd](https://learn.microsoft.com/en-us/azure/developer/azure-developer-cli/install-azd)).
- PowerShell 7+ (Windows only).
- Git.
- Python 3.12.
- An Azure AI Services resource or agreement to Responsible AI terms.

## Provision with AZD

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