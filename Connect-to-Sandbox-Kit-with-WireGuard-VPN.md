<h1><span>Connect to a Sandbox Kit deployment</span></h1><p><span>Sandbox Kit uses WireGuard to provide private access to its web applications. Each person connects with their own device and VPN key.</span></p><h2><span>Prerequisites</span></h2><ul><li><span>An active Sandbox Kit deployment and a site address from its operator.</span></li><li><span>A computer with the </span><a href="https://www.wireguard.com/install/"><span><span><span>WireGuard client</span></span></span></a><span> installed.</span></li><li><span>A repository operator with </span><strong><span>Write, Maintain or Admin</span></strong><span> access to run the VPN workflow. If you have that access, you can register your own device; otherwise, ask an operator.</span></li><li><span>Trust appropriate for sandbox access: connected VPN users can currently open Kibana, Kafka UI and the test mail inbox without an additional sign-in. These tools may contain operational information and one-time codes.</span></li></ul><h2><span>1. Create your device key</span></h2><ol start="1"><li><span>Open WireGuard and choose </span><strong><span>Add Empty Tunnel</span></strong><span>.</span></li><li><span>Give the tunnel a recognizable name, such as </span><code dir="ltr">sandbox-kit</code><span>.</span></li><li><span>Copy the displayed </span><strong><span>public key</span></strong><span> and give it to the repository operator.</span></li></ol><p><strong><span>Keep the private key on your device.</span></strong><span> Do not paste it into GitHub or send it to anyone.</span></p><h2><span>2. Register the device</span></h2><p><span>The operator opens </span><strong><span>Actions → Sandbox Kit personal VPN access → Run workflow</span></strong><span> and enters:</span></p><div><div><div>
Field | Value
-- | --
operation | add
environment | The deployment ID from sandbox-kit.config.json, such as sandboxkit
person | A short lowercase label for the user, such as alex
device | A lowercase device label, such as laptop
public_key | The public key created on the device

</div></div></div><p><span>The operator controls the access duration in </span><code dir="ltr">access.personal_vpn_expiry_hours</code><span> in </span><code dir="ltr">sandbox-kit.config.json</code><span>. The current deployment is configured for </span><strong><span>24 hours</span></strong><span>.</span></p># Connect to a Sandbox Kit deployment

Sandbox Kit uses WireGuard to provide private access to its web applications. Each person connects with their own device and VPN key.

## Prerequisites

- An active Sandbox Kit deployment and a site address from its operator.
- A computer with the [[WireGuard client](https://www.wireguard.com/install/)](https://www.wireguard.com/install/) installed.
- A repository operator with **Write, Maintain or Admin** access to run the VPN workflow. If you have that access, you can register your own device; otherwise, ask an operator.
- Trust appropriate for sandbox access: connected VPN users can currently open Kibana, Kafka UI and the test mail inbox without an additional sign-in. These tools may contain operational information and one-time codes.

## 1. Create your device key

1. Open WireGuard and choose **Add Empty Tunnel**.
2. Give the tunnel a recognizable name, such as `sandbox-kit`.
3. Copy the displayed **public key** and give it to the repository operator.

**Keep the private key on your device.** Do not paste it into GitHub or send it to anyone.

## 2. Register the device

The operator opens **Actions → Sandbox Kit personal VPN access → Run workflow** and enters:

| Field | Value |
|---|---|
| `operation` | `add` |
| `environment` | The deployment ID from `sandbox-kit.config.json`, such as `sandboxkit` |
| `person` | A short lowercase label for the user, such as `alex` |
| `device` | A lowercase device label, such as `laptop` |
| `public_key` | The public key created on the device |

The `person` and `device` labels identify the peer for later renewal, replacement or revocation. They appear in the workflow summary and logs.

## 3. Get your connection settings

After the run succeeds, open the run’s **Summary**. The **VPN access** section shows the settings and expiry time. The operator can share these settings with you if you cannot access the run.

In WireGuard, deactivate and edit the empty tunnel. Keep its existing `PrivateKey` line and add the values from the summary:

```ini
[Interface]
PrivateKey = <keep the key generated on your device>
Address = <from the run summary>
MTU = <from the run summary>

[Peer]
PublicKey = <server public key from the run summary>
Endpoint = <from the run summary>
AllowedIPs = <from the run summary>
PersistentKeepalive = <from the run summary>
```

Save and activate the tunnel.

> **Example:** The workflow summary shows the connection settings and expiry.
>
> [View an example VPN access run](https://github.com/mosip-asia/sandbox-kit/actions/runs/46342932135)
>
> Example VPN access summary: <img width="1120" height="623" alt="image" src="https://github.com/user-attachments/assets/e6057f5d-85ea-4d94-a8af-7de9535e8609" />

## 4. Check access

Check that WireGuard shows a **recent handshake**, then open a sandbox site supplied by the operator.

VPN access connects your device to the sandbox websites. Individual applications may also require their own user accounts. The personal VPN is scoped to HTTPS access to the deployment’s web hosts.

## Extend or remove access

| Situation | What the operator does |
|---|---|
| Access is about to expire | Run `add` again with the same `person`, `device` and public key. Update the tunnel if the returned settings differ. |
| You have a new key | Run `replace` with the same `person` and `device`, and the new public key. |
| You have another device | Run `add` with a new device label and that device’s public key. |
| Access is no longer needed | Run `revoke` with the `person` and `device` labels. |
| A new deployment replaces the old one | Register the device again and update the tunnel with the new settings. |

The operator controls the access duration in `access.personal_vpn_expiry_hours` in `sandbox-kit.config.json`. The current deployment is configured for **24 hours**.