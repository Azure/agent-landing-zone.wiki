# Getting Started

## Prerequisites

To deploy this template, you need:
- An Azure subscription.
- An Azure user with **Contributor** and **User Access Admin** permissions.
- Azure Developer CLI ([Install azd](https://learn.microsoft.com/en-us/azure/developer/azure-developer-cli/install-azd)).
- PowerShell 7+ (Windows only).
- Git.
- Python 3.12.
- An Azure AI Services resource or agreement to Responsible AI terms.

## Quickstart

```shell
azd init -t azure/gpt-rag
azd provision
```

👉 For advanced deployments, see [Deployment](Deployment).