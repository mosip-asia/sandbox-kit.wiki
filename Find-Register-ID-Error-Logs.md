Use Kibana to find register-id error messages by the reference ID shown to the user.

## Prerequisites

- A running RDI deployment with register-id and Kibana enabled. Ask the operator for the deployment's Kibana URL.
- A personal WireGuard peer with access to that deployment. Follow the [VPN guide](https://github.com/mosip-asia/sandbox-kit/wiki/Connect-to-Sandbox-Kit-with-WireGuard-VPN) and activate the tunnel.
- Permission from the sandbox operator to view operational logs. In the tested RDI setup, Kibana has no separate sign-in and VPN users can access logs. The personal VPN does not by itself provide Kubernetes API access.

## Find an error in Kibana

1. Connect the VPN and open `https://kibana.<deployment-domain>/` using the URL supplied by the operator.
2. Open **Discover** from the navigation menu. Select the `logstash*` data view if prompted.
3. Set the time range to cover the attempt, such as **Last 24 hours**. Check the displayed timezone if searching by time.
4. Enter this in the search bar, replacing the example with the reference shown by register-id:

```text
message : "YOUR_REFERENCE_ID"
```

5. Run the search. Expand a matching row and read its `message` field. Check the namespace and container are `register-id` if results from other services appear. Duplicate entries can occur.
6. Share the relevant error message with the development team. If nothing appears, widen the time range and check the reference ID; the pod may have restarted or logs may not have been collected.

This browser procedure is based on the tested RDI setup. The two reference IDs from 1 December 2026 were found through Kibana's search API; the Discover steps have not yet been tested interactively.

## Alternative for a Kubernetes operator

An operator with a separately configured kubeconfig, network access to the correct Kubernetes API and permission to read `pods/log` in namespace `register-id` can run:

```sh
kubectl config current-context
kubectl logs -n register-id deployment/register-id -c register-id --since=24h | grep -F "YOUR_REFERENCE_ID"
```

Confirm the context is the intended Sandbox Kit cluster before running the log command. VPN access to websites does not automatically provide this Kubernetes access. This command reads a selected current pod; logs from other replicas or earlier containers may need separate inspection.

Logs can contain sensitive data in other deployments. Share only with the appropriate team and never publish tokens, keys or credentials in issues or public logs.