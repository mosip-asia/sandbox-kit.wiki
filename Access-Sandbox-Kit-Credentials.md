Sandbox Kit stores generated operator credentials in a protected store in the AWS account hosting the deployment. This guide shows an authorized operator how to retrieve a website sign-in securely.

## Before you begin

- An administrator must grant your AWS identity access to the protected credential store. Authorized reader roles are configured in `aws.store_reader_roles`; changing the configuration alone does not grant access until AWS permissions are applied.
- For the command-line method below, install Python 3 and the AWS CLI, configure an authorized AWS CLI profile, and check out the Sandbox Kit repository and configuration used for the deployment. The AWS Console method does not require these tools.
- To open the websites, connect using the [WireGuard VPN guide](https://github.com/mosip-asia/sandbox-kit/wiki/Connect-to-Sandbox-Kit-with-WireGuard-VPN). VPN or GitHub access alone does not grant access to the credential store.

## 1. Find the deployment and chain ID

In your repository, open **Actions**, choose **Sandbox Kit orchestrator**, and run **status** for the appropriate profile. Find the current chain ID in the run summary, for example `chain-123456789`. An operator can provide it if you cannot run the workflow.

The commands below use the deployment ID, not the profile selector. For example, the RDI deployment ID can be `sandboxkit`; check the configuration for your deployment. Use the current chain ID after every new deployment.

## Alternative: use the AWS Console

This method requires no terminal. It opens the complete secret bundle, which contains multiple sensitive credentials. Use a private device and do not share your screen. The command-line method below retrieves only the selected sign-in and checks the active deployment; direct S3 access does not perform those checks.

1. In the **Sandbox Kit orchestrator** status summary, note the deployment ID and **generation** of the current deployment. Ask an operator if you cannot view it. Do not select an older generation.
2. Sign in to the [AWS Console](https://console.aws.amazon.com/) for the deployment account using an authorized store-reader role. Your role needs permission to read the S3 object and decrypt it using its KMS key. Ask your AWS administrator if access is denied.
3. Open **S3**, and find the protected bucket named `sbk-chain-<deployment-id>-<account-id>-<region>`. This is different from the Terraform state bucket. If you cannot list buckets, ask your administrator for the exact bucket and object path.
4. Navigate to `environments/<deployment-id>/generations/<current-generation>/generated-secrets/runner-inputs`. Select the object and choose **Open**, or download it and open it locally in a text editor. AWS may download the object depending on your browser.
5. In the JSON document, locate the field for the website in the table below. Use the website URL from your deployment summary or operator, connect to the VPN, then sign in.
6. Close the document and securely delete any downloaded copy when finished. Do not upload, commit, or share the bundle.

| Website | JSON field | Username |
| --- | --- | --- |
| Keycloak admin | `external_generated.keycloak_admin_password` | `admin` |
| Observation Keycloak | `observation.keycloak_admin_password` | `admin` |
| Rancher | `rancher_runtime.admin_password` | `admin` |
| MinIO | `external_generated.bootstrap.minio_root_password` | Value of `external_generated.bootstrap.minio_root_user` |
| Grafana | `prerequisites.grafana_admin_password` | `admin` |

The dots indicate nested JSON keys. Some fields may not exist for a given profile. If the generation is missing, the bundle is unavailable, or the field is absent, ask your operator rather than using credentials from an earlier deployment.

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