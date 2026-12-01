Use the **Sandbox Kit application update** workflow to deploy a new register-id image to a running RDI sandbox. This updates the application without rebuilding the MOSIP environment.

## Before you begin

- You need **Write, Maintain or Admin** access to the Sandbox Kit repository.
- The RDI sandbox must be deployed and running, with no conflicting lifecycle or application update in progress.
- Obtain the new image digest from the DPI build. It must be an immutable digest in the form `sha256:` followed by 64 lowercase hexadecimal characters. The image must belong to `ghcr.io/mosip-asia/dpi-register-id`.
- Find the current **deployment ID** and **chain ID** in the Sandbox Kit orchestrator's `status` run summary. The deployment ID might be `sandboxkit`; it is not the profile name `rdi-reference`.
- To test the app afterward, connect to the sandbox using the [WireGuard VPN guide](https://github.com/mosip-asia/sandbox-kit/wiki/Connect-to-Sandbox-Kit-with-WireGuard-VPN).

## 1. Check the sandbox

1. Open your Sandbox Kit repository on GitHub.
2. Select **Actions** and open **Sandbox Kit application update**.
3. Select **Run workflow**.
4. Choose the repository's configured branch, normally `main`.
5. Enter:

   | Field | Value |
   | --- | --- |
   | `operation` | `check` |
   | `environment` | Your deployment ID, for example `sandboxkit` |
   | `chain_id` | The current chain ID from the orchestrator status. eg. `chain-43210123456` |
   | `image_digest` | The new digest, including the `sha256:` prefix. eg. `sha256:123ab4c5d6789efg055e7f8a94b76e3f83f15043d8d4318cfd07c4861e1234e5` |

6. Select **Run workflow**, open the new run and wait for it to finish.
7. Check that the run succeeds and its summary reports the application is ready.

If the check is refused, confirm that the sandbox is running, the chain ID is current and no other deployment or update is in progress.

## 2. Deploy the new image

1. Open **Sandbox Kit application update** and select **Run workflow** again.
2. Use the same branch, deployment ID, chain ID and image digest.
3. Set `operation` to **`deploy`** and start the workflow.
4. Open the run and wait for it to finish. The summary reports the application update result.

Enter the new digest explicitly. Leaving the field blank selects the image pinned in the repository, which might not be the new build.

## 3. Test the application

1. Connect to the sandbox VPN.
2. Open the register-id URL supplied by the sandbox operator.
3. Check that the app loads and test the relevant enrolment flow.
4. If an attempt fails, note its reference ID and follow [Find Register ID Error Logs](https://github.com/mosip-asia/sandbox-kit/wiki/Find-Register-ID-Error-Logs).

A successful update and health check confirm that the application started. They do not by themselves prove enrolment or face authentication.

## 4. Roll back if needed

If the new version causes a problem and an earlier Helm release revision exists:

1. Run **Sandbox Kit application update** again.
2. Select `rollback` and enter the same deployment ID and current chain ID.
3. Wait for the run to finish and test the application again.

Application drafts and sessions use in-memory storage and may be lost when the app restarts. Coordinate the update or rollback with anyone actively testing.