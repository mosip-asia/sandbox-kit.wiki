Sandbox Kit stores generated operator credentials in a protected store in the AWS account hosting the deployment. This guide shows an authorized operator how to retrieve a website sign-in securely.

## Before you begin

- An administrator must grant your AWS identity access to the protected credential store. Authorized reader roles are configured in `aws.store_reader_roles`; changing the configuration alone does not grant access until AWS permissions are applied.
- Install Python 3 and the AWS CLI, configure an authorized AWS CLI profile, and check out the Sandbox Kit repository and configuration used for the deployment.
- To open the websites, connect using the [WireGuard VPN guide](https://github.com/mosip-asia/sandbox-kit/wiki/Connect-to-Sandbox-Kit-with-WireGuard-VPN). VPN or GitHub access alone does not grant access to the credential store.

## 1. Find the deployment and chain ID

In your repository, open **Actions**, choose **Sandbox Kit orchestrator**, and run **status** for the appropriate profile. Find the current chain ID in the run summary, for example `chain-123456789`. An operator can provide it if you cannot run the workflow.

The commands below use the deployment ID, not the profile selector. For example, the RDI deployment ID can be `sandboxkit`; check the configuration for your deployment. Use the current chain ID after every new deployment.

## 2. Select your AWS profile

Open a terminal on your computer in the root of your Sandbox Kit checkout. Replace the example values with your AWS profile, deployment ID and current chain ID:

```sh
cd /path/to/your/sandbox-kit
export AWS_PROFILE="your-aws-profile"
DEPLOYMENT_ID="sandboxkit"
CHAIN_ID="chain-REPLACE_WITH_CURRENT_ID"
aws sts get-caller-identity
```

The last command confirms which AWS identity you are using. If you use AWS IAM Identity Center, sign in to your configured profile first. If access is denied, ask your AWS administrator to check the role and protected-store permissions.

## 3. List available sign-ins

```sh
python3 scripts/operations/retrieve_credential.py --environment "$DEPLOYMENT_ID" --list
```

The list shows site identifiers and where credentials are stored; it does not retrieve a password. Availability depends on your profile and deployment.

| Site ID | Sign-in | Profile |
| --- | --- | --- |
| `iam` | Keycloak administrator | RDI and Hackathon |
| `iam-observ` | Observation Keycloak administrator | RDI |
| `rancher` | Rancher administrator | RDI |
| `minio` | MinIO | RDI |
| `grafana` | Grafana administrator | RDI; confirm the site address with your operator |

## 4. Retrieve a credential

Create a private directory, then retrieve the desired site. This example retrieves the Keycloak administrator sign-in:

```sh
mkdir -p private
python3 scripts/operations/retrieve_credential.py --environment "$DEPLOYMENT_ID" --chain-id "$CHAIN_ID" --site iam --output private/keycloak-admin.txt
```

For another site, replace `iam` with its site ID and choose a new output filename. The tool does not overwrite an existing file.

The file contains the URL, username and password in plain text and is created with owner-only permissions (`0600`). Open it locally in a text editor, connect to the VPN and sign in at the listed URL. The command does not print the password.

## 5. Keep the credentials private

- Never commit or upload the file, paste its contents into GitHub Actions, issues or chat, or share screenshots containing credentials.
- Delete your local copy when it is no longer needed, and use an approved secure channel if an administrator must share access.
- These are operator credentials. Personal MOSIP user accounts and WireGuard private keys are separate.

For the complete operator guide, see [Using your Sandbox](https://github.com/mosip-asia/sandbox-kit/blob/main/docs/USING-YOUR-SANDBOX.md).