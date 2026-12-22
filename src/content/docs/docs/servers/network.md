---
title: Server addresses and network access
description: Read IPv4, IPv6, and NAT endpoints, select a primary IPv4, and distinguish saved network settings from guest configuration.
contentId: servers-network
owner: 8Labs support
reviewedVersion: "LabsPanel 6.0.52"
reviewedDate: "2026-12-23"
translationStatus: original
---

The panel displays assigned addresses and network metadata. A displayed address, saved primary choice, or NAT record does not prove external connectivity.

## Audience, permissions, and prerequisites

This guide is for server owners and authorized collaborators at [cloud.8labs.id](https://cloud.8labs.id). Available address types and NAT mappings depend on your service.

Changing the primary IPv4 or nameservers requires `settings.manage`. This does not grant `firewall.manage` or permission to allocate new addresses.

Before changes, record the existing configuration and confirm working [console access](/docs/servers/console/). Arrange a maintenance window if guest changes require downtime.

## Choose the address for your connection

| Network | Connect to |
| --- | --- |
| Public IPv4 | The assigned public IP and the port where your service listens. Check the server and guest firewall rules. |
| NAT IPv4 | The gateway host and **public** port under **Overview → Network**. The gateway forwards traffic to the private guest port. |
| Virtual network | The address on that network from a connected peer. This does not provide an internet-facing port. |

For example, if the mapping shows `gateway.example:2204 → :22`, connect to `gateway.example` on port `2204`. Keep SSH listening on port `22` inside the guest. Replace the example with your assigned endpoint. If a mapping is missing, contact support before changing the guest address.

## Read assigned IPv4 and IPv6 addresses

1. Open the server's **Overview** and locate **Network**.
2. Read each address, prefix, **GW** gateway, and displayed MAC address.
3. Use **Copy IP address** to copy the address without its prefix.
4. Check whether your connection uses a public address or a recorded NAT endpoint.

IPv6 appears when assigned. Its presence does not confirm guest configuration, a usable route from your device, or an allowed firewall path. The **Primary IP** selector is IPv4-only.

Do not invent a gateway, configure an unassigned address, or copy another customer's network settings. Ask support if no address is assigned.

Examples such as `192.0.2.10`, `198.51.100.20`, and `2001:db8::10` are documentation addresses, not usable service endpoints.

<span id="choosing-the-primary-ipv4"></span>

## Choose the primary IPv4

1. Open **Settings → General → Primary IP**.
2. Review the assigned IPv4 addresses, prefixes, and gateways.
3. Select the intended address and wait for the result.
4. Confirm that the selected address remains marked as primary.
5. Use the console to verify the guest's actual address and route before changing DNS or disconnecting.

The choice saves primary-IP metadata and resynchronizes cloud-init network configuration. Without an explicit primary, the first assigned address is used.

**Saved does not mean applied inside the guest.** Follow your operating system's cloud-init requirements. Plan any required shutdown or startup; do not assume a running guest changed its active route.

The metadata save and network synchronization are separate stages. If an error occurs, refresh the selection and inspect guest connectivity before retrying. Ask support to reconcile a saved choice with a failed sync.

This control does not select migration traffic or configure virtual network topology.

<span id="firewall-protection-during-network-changes"></span>

## Understand firewall preservation during synchronization

Primary-IP changes and assigned-address synchronization preserve existing firewall rules, inbound/outbound default policies, custom IP sets, and other adapters' anti-spoofing sets.

LabsPanel reconciles only `ipfilter-net0`: it adds assigned IPv4 and IPv6 addresses before removing stale members. It does not delete and recreate that set. VM firewall and IP filtering remain enabled; adapter model, rate limits, and other settings are retained.

Routine synchronization does not reset default policies, including `DROP`. Newly cloned servers receive initial `ACCEPT` defaults only where the template has no explicit policy.

Preserving policy is not a connectivity guarantee. A restrictive policy can still block access to the new address.

<span id="reviewing-a-web-firewall-preset"></span>

### Review a web firewall preset safely

**Firewall → Review web preset** opens a review; it does not immediately apply rules. See the [firewall guide](/docs/servers/firewall/) before applying it.

The preset opens management, HTTP, and HTTPS ports to every source before existing rules. It can override existing source restrictions. Application is not atomic, and partial failures leave created rules in place.

Keep a working console available. Use individual rules instead if management access must remain source-restricted.

<span id="port-forwards-nat"></span>

## Connect through recorded NAT port forwards

Eligible ElasticLabs NAT owners can manage ports once the service is active. VirtualLabs and public IPv4 plans do not include this feature. Buying a VM does not open SSH or RDP.

1. Sign in as the VM owner. Open **Overview → Network → Port forwarding** and check the allowance and existing mappings.
2. If no mapping matches, select **Add port forward**. Choose **SSH**, **RDP**, or **Custom**. Enter the **Private port** your service listens on. For a custom service, select its protocol.
3. Select **Create forward** once. If you see **Pending** or **Applying changes**, wait for **Configured**. Do not submit a duplicate.
4. Connect to the gateway and public port on the left of the arrow. The number on the right is the port inside the VM. For manual records, use **Copy endpoint** when available.

Replace these example addresses and ports with the values in your panel.

| TCP mapping | Connect from the internet to | Service port in the VM |
| --- | --- | --- |
| SSH | `gateway.example.com:20022` | `22` |
| RDP | `gateway.example.com:43389` | `3389` |

**If a control is missing**

- **Read-only** mappings require support to change. Imported mappings still count toward the allowance.
- If all slots are used, choose **Remove** only for an unused mapping. Confirm and wait for a free slot. This interrupts connections through that port.
- **Requests disabled** restricts changes. **Paused by admin** means forwarding is being paused. For missing access, failed confirmation or extra slots, [contact support](/docs/help/contact/). Include the server ID, protocol, private port and visible status. Never send passwords or private keys.

### Change the SSH or RDP port in the VM

Open the [console](/docs/servers/console/) before changing ports. Keep your existing session open until a new connection succeeds.

For example, you want to move SSH from private port `22` to `2222`. Make SSH listen on `2222` and allow it in the guest firewall. Select **Change private port**, enter `2222`, then select **Save private port**. Wait for **Configured**. The public port stays the same. Test a new connection through the confirmed public endpoint. Close unused access to the old port only after the test succeeds.

A panel record does not prove traffic reaches your VM. If the connection fails, check the guest service, protocol, and both firewalls. Ask support to verify the gateway rule before retrying.

## Nameservers and DNS

**Settings → General → Nameservers** changes the server's DNS resolver settings, not your domain's authoritative DNS records.

Enter approved resolver IP addresses and select **Save**. Linux requires shutdown followed by startup, not **Restart**, for this panel's cloud-init update path. For Windows, leave the server powered on so the update can be applied.

Confirm resolution inside the guest after application. Changing resolvers does not publish an A or AAAA record for your website.

## Troubleshooting and escalation

| Symptom                            | Evidence and safe next action                                                                                        |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| No IPv4 or IPv6 shown              | Check the correct server. Ask support about assigned addresses and your plan; do not assign a guessed address.       |
| Primary saved, old IP still active | Inspect the guest through the console. Check cloud-init and the OS network configuration before scheduling downtime. |
| NAT endpoint times out             | Confirm public host, public port, and protocol. Ask support to verify the gateway rule and target.                   |
| Public IP works, domain fails      | Check the domain's A/AAAA records and resolver results. A stale AAAA record can select a different route.            |
| Connection refused                 | Check whether the guest service listens on the intended port. A firewall allow does not start a service.             |
| Timeout after address change       | Inspect guest routing, panel firewall order, and guest firewall. Do not disable every firewall as a shortcut.        |

Escalate persistent sync failures, missing assignments, or gateway issues to [8Labs support](/docs/help/contact/). Include server ID, timestamp, endpoint, protocol, error, and redacted guest observations. Never include private keys or passwords.

<span id="see-also"></span>

## Related guides

- [Firewall rules](/docs/servers/firewall/)
- [Server settings](/docs/servers/settings/)
- [SSH access](/docs/getting-started/ssh/)
- [RDP access](/docs/getting-started/rdp/)
- [Organize servers](/docs/servers/folders/)
- [Troubleshooting](/docs/troubleshooting/overview/)
