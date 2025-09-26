# Networking

When deploying the Zero Trust Architecture (ZTA), all services will be configured to utilize non-public endpoints.  This involves disabling public access and only allowing traffic over private endpoints and their corresponding IP addresses.

## Virtual Network

All resources will need to be joined to a [virtual network](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview).  This virtual network must be in the same region as the resources.  In most cases, these will need to "peer" with other virtual networks in order to gain access to the resources inside of them.

This means the virtual network address range must not "colide" with any other virtual network address ranges of the remote virtual networks that need to be peered with.

**Ensure that the networking team assigns you the proper set of address ranges from their available inventory**.  Most networking groups will keep a spreadsheet of their assigned ranges and their routing.  This should be verified during your deployment.

## Subnets

The solution utilize several different subnets as part of our deployment.  These have specific ranges to them for specific valid reasons.  You should not deviate from these ranges without verifying with one of the repo or Microsoft maintainers.

## Service Endpoints

[Service endpoints](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-service-endpoints-overview) provide secure and direct connectivity to Azure services over an optimized route through the Azure backbone network.  Think of them as a helpful hint to the resources in the network that they must use private networking (and not public network) to route to other services.

Several of the subnets have services endpoints added to them.

## Private Endpoints

A [private endpoint](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview) is a resource that is created per resource and is responsible for creating the DNS entry into the private DNS zone.

## Network Interfaces

Every private endpoint will have a corresponding [network interface](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-network-interface?tabs=azure-portal) with an IP address assigned from the attached subnet.  The combination of the two allow for the billing of the traffic based on usage.  Regular traffic between resources is normally not charged, but when utilizing ZTA, this traffic does come with some added but relatively nomial costs.

## Shared Private Links (SPLs)

In some cases, traffic from one resource must be tunneled to other resources.  This is done via the [Azure Private link service](https://learn.microsoft.com/en-us/azure/private-link/private-link-service-overview).  This is the case for AI Search where [Shared private links](https://learn.microsoft.com/en-us/azure/search/search-indexer-howto-access-private?tabs=portal-create) must be created.  The crawler is an internal process that needs to be able to access resources outside of it, but via the private endpoints and IP addresses.  Only some resources are supported via this method of communication.  Resources such as Azure Container Apps and Azure Kubernetes Service are not enabled for this.

## NAT Gateways

By default, virtual network attached resources will not have internet connectivity.  This is a new change that started in mid-2025.  This means all virtual network resources that need outbound connectivity will require a [NAT Gateway](https://learn.microsoft.com/en-us/azure/nat-gateway/nat-overview) to redirect the outbound traffic through.

## DNS

Domain Name Service (DNS) is responsbile for translating fully qualified names (microsoft.com) to IP Addresses.  There are public and private DNS servers.  Public servers allow for routing on the internet, whereas private ones (like inside corporate networks) allow for routing to private services.  Just like any other network, virtual networks must be able to tell their devices what the DNS server are to use.  For more information, review [Azure DNS Overview.](https://learn.microsoft.com/en-us/azure/dns/dns-overview)

### Private DNS Zones

When deploying ZTA resources, a [private DNS zone](https://learn.microsoft.com/en-us/azure/dns/private-dns-privatednszone) must be created for each domain of which resources will reside.  You will see over 10+ zones created to support the resources that are deployed via ZTA.  Each of these are responsible to responding to DNS queries for the private resources in the virtual network.  These zones get assosicated to the virtual network via [virtual network links](https://learn.microsoft.com/en-us/azure/dns/private-dns-virtual-network-links) so than anything attached to the virtual network will be able to resolve resources inside.  Anything outside the virtual network, WILL NOT know about the resources inside.

External DNS would need to be updated to allow for this and routes will need to be present to allow external devices to be able to send network traffic to those resources.

### Corporate DNS

Companies will typically have a hub and spoke network setup where [global DNS servers](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-name-resolution-for-vms-and-role-instances?toc=%2Fazure%2Fdns%2Ftoc.json&tabs=redhat#name-resolution-that-uses-your-own-dns-server) will be hosted that have forwarders to the DNS servers in other virtual networks.  Our deployment has no knowledge of these global/corporate DNS servers and it is the responsibity of the networking teams to add/configure these.

#### Forwarders

[Forwarding](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-name-resolution-for-vms-and-role-instances?toc=%2Fazure%2Fdns%2Ftoc.json&tabs=redhat#name-resolution-that-uses-your-own-dns-server) is a method where global DNS servers know about other DNS servers and are able to forward traffic to them.  This is another option for networking teams to allow external devices to know about and route to resources in the virtual network.

#### Private DNS Resolvers

[Azure DNS Private Resolver](https://learn.microsoft.com/en-us/azure/dns/dns-private-resolver-overview) is a fully managed, highly available service that enables secure and seamless DNS resolution between Azure virtual networks and on-premises environments

## Common Issues

### Cannot connect to resource from outside Virtual Network

This means the corporate DNS server does not have DNS entries (A or CNAME records) for the resources in the virtual network.  You will need to do one of two things:

- Add the records to the corporate DNS
- Add forwarders to the private DNS zones in the virtual network
- Add entries into your Windows or Linux HOST files

## Access is denied

Ensure that your DNS entries have been added to the private DNS or corporate DNS.  The lack of a private IP address will cause traffic to be routed over the public internet.  This is by default not allowed in a ZTA deployment.
