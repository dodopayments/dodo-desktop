# Releasing Dodo Payments Desktop App

| Platform | Artifacts |
|----------|-----------|
| Windows | `.msi`, `.exe` |
| macOS | `.dmg`, `.app` |
| Linux | `.deb`, `.AppImage` |

All releases are distributed via **GitHub Releases**. The website links to the latest release for downloads. Auto-update is driven by the same GitHub Releases endpoint.

---

## Version Bumping

Update the version in all three files before tagging:

1. `package.json` → `"version"`
2. `src-tauri/tauri.conf.json` → `"version"`
3. `src-tauri/Cargo.toml` → `version`

```powershell
git add -A
git commit -m "chore: bump version to 1.0.0"
git tag v1.0.0
git push origin main --tags
```

---

## GitHub Releases

Pushing a `v*` tag triggers `build.yml`, which builds all platforms and creates a draft GitHub Release.

1. Push tag → CI builds all platforms
2. GitHub → Releases → edit the draft → add release notes → publish

**Artifacts:**
- Windows: `Dodo Payments_x.y.z_x64-setup.exe`, `Dodo Payments_x.y.z_x64_en-US.msi`
- macOS: `Dodo Payments_x.y.z_aarch64.dmg`, `Dodo Payments_x.y.z_x64.dmg`
- Linux: `dodo-payments_x.y.z_amd64.deb`, `dodo-payments_x.y.z_amd64.AppImage`
- **Updater bundles** (when signing key is configured): `Dodo Payments.app.tar.gz`, `...setup.exe`, `...AppImage` + matching `.sig` files, plus a `latest.json` manifest

> **Only publish releases as "latest"** once you've verified them. The installed app polls `https://github.com/dodopayments/dodo-desktop/releases/latest/download/latest.json` every 4 hours — marking a broken release as "latest" will auto-update all users to it. Use pre-release flags for anything not production-ready.

---

## Auto-Update

Installed apps check for updates every 4 hours (and on startup). When a new version is detected:
1. The updater downloads and stages the update silently in the background.
2. A native notification informs the user that the update will apply on next restart.
3. If the user doesn't restart within 24 hours, a native dialog prompts them to restart now.
4. Users can manually check via `Dodo Payments → Check for Updates…` (macOS menu bar).

**Scope**: GitHub Releases only. Users who install via Mac App Store or Microsoft Store receive updates through those stores' own mechanisms (Tauri's updater is not involved).

**Not auto-updatable**: `.deb` packages (direct users to `.AppImage` for auto-update on Linux).

### Updater Signing Keys (one-time setup)

Tauri's updater requires its own signing keypair, distinct from OS code-signing certs. **If this key is lost, all existing installs become permanently un-updateable.**

1. Generate a keypair locally:
   ```bash
   pnpm tauri signer generate -w ~/.tauri/dodo-payments.key
   ```
   You'll be prompted for a password — store it somewhere durable (e.g. 1Password).

2. Back up `~/.tauri/dodo-payments.key` + password to 1Password. **No other copies.**

3. Copy the public key into `src-tauri/tauri.conf.json` → `plugins.updater.pubkey` (replacing the `REPLACE_WITH_CONTENTS_OF_dodo-payments.key.pub` placeholder):
   ```bash
   cat ~/.tauri/dodo-payments.key.pub
   ```

4. Add GitHub secrets:

   | Secret | Value |
   |--------|-------|
   | `TAURI_SIGNING_PRIVATE_KEY` | Full contents of `~/.tauri/dodo-payments.key` |
   | `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` | Password from step 1 |

Once these are set, CI will auto-sign updater bundles and upload `latest.json` alongside release artifacts. Without them, CI still produces installers but skips updater artifacts (builds continue to succeed).

### Key Rotation

If the private key is compromised, full rotation is not possible without forcing affected users to reinstall manually. See `.sisyphus/plans/auto-update.md` → Appendix A for the transitional-version procedure.

---

## Code Signing

Signing steps are already in `build.yml`. macOS signing activates when its secrets are set; without them, the build still succeeds, just unsigned. A Windows release build fails if it cannot sign.

### macOS

Requires an [Apple Developer Program](https://developer.apple.com/programs) membership ($99/year).

1. In [Certificates, IDs & Profiles](https://developer.apple.com/account/resources/certificates/list), create a **Developer ID Application** certificate.
2. Export it from Keychain Access → right-click → Export → save as `.p12`.
3. Encode and add to GitHub secrets:
   ```bash
   openssl base64 -A -in certificate.p12 -out certificate-base64.txt
   ```

**GitHub secrets required:**

| Secret | Value |
|--------|-------|
| `APPLE_CERTIFICATE` | Base64-encoded `.p12` |
| `APPLE_CERTIFICATE_PASSWORD` | Password for the `.p12` |
| `KEYCHAIN_PASSWORD` | Any password (used for the temporary CI keychain) |
| `APPLE_ID` | Your Apple ID email |
| `APPLE_PASSWORD` | [App-specific password](https://support.apple.com/en-us/102654) for notarization |
| `APPLE_TEAM_ID` | Your 10-character team ID |

### Windows

Uses [**Microsoft Artifact Signing**](https://learn.microsoft.com/en-us/azure/artifact-signing/) (formerly Trusted Signing), Microsoft's managed code signing service. The signing keys stay in Azure and each certificate lives for 3 days, so there is no `.pfx` file to store or renew. The timestamp keeps a signature valid after its certificate expires.

#### Azure setup

| Resource | Value |
|--------|-------|
| Subscription | `601b3bf0-0162-4ae0-b7a7-e48c12cd206f` |
| Tenant | `278d39c7-7696-4969-a592-999c97739ca6` |
| Artifact Signing account | `dodo-code-signing` (East US, `https://eus.codesigning.azure.net`) |
| Certificate profile | `dodo-public-trust` (Public Trust) |
| Certificate subject | `CN=Dodo Payments Inc, O=Dodo Payments Inc, L=Dover, S=Delaware, C=US` |
| App registration | `github-dodo-desktop-signing` (client ID `c4ee5580-2bce-480c-a4c5-ab3b9026a943`) |

The endpoint, account and profile are in `src-tauri/artifact-signing/metadata.json`. To rebuild the account, follow Microsoft's [quickstart](https://learn.microsoft.com/en-us/azure/artifact-signing/quickstart) and update that file. Identity validation can take several business days.

#### CI authentication (OIDC only)

CI signs in as the app registration with a GitHub OIDC token. There is no client secret; do not add one. The app registration needs:

1. **Federated credentials** with issuer `https://token.actions.githubusercontent.com` and audience `api://AzureADTokenExchange`:
   - Subject `repo:dodopayments/dodo-desktop:ref:refs/heads/main`, for manual builds from `main`.
   - A claims-matching expression for `repo:dodopayments/dodo-desktop:ref:refs/tags/v*`, for releases. A plain subject does not support wildcards.
2. **The signer role** on the signing account. Owner or Contributor is not enough:
   ```bash
   az role assignment create \
     --assignee c4ee5580-2bce-480c-a4c5-ab3b9026a943 \
     --role "Artifact Signing Certificate Profile Signer" \
     --scope "/subscriptions/601b3bf0-0162-4ae0-b7a7-e48c12cd206f/resourceGroups/<rg>/providers/Microsoft.CodeSigning/codeSigningAccounts/dodo-code-signing"
   ```

Set these under **Settings → Secrets and variables → Actions → Variables** (they are not sensitive):

| Variable | Value |
|--------|-------|
| `AZURE_CLIENT_ID` | Client ID of the app registration |
| `AZURE_TENANT_ID` | Tenant ID |
| `AZURE_SUBSCRIPTION_ID` | Subscription ID |

#### How CI signs

1. `azure/login` signs in to Azure CLI.
2. CI requests the signing access token right away. The GitHub OIDC token expires within minutes, and Azure CLI cannot get a new access token after that. The cached one lasts about an hour, so signing must finish within that time.
3. CI installs a pinned version of Microsoft's [Artifact Signing client](https://www.nuget.org/packages/Microsoft.ArtifactSigning.Client). To update it, change `CLIENT_VERSION` and `CLIENT_SHA256` in `build.yml`.
4. Tauri runs `bundle.windows.signCommand` from `tauri.conf.json` on every binary and installer: `signtool` with the client library and the Azure CLI session.
5. CI checks that the `.exe` and `.msi` installers have a valid, timestamped signature from Dodo Payments Inc.

If the Azure login fails:

- On a `v*` tag in this repo, the Windows job fails. macOS and Linux can still upload to the draft release, so never publish a draft from a failed run.
- On a manual build of a branch, or in a fork, CI logs a warning and builds unsigned installers.

Azure only trusts runs from `main` and `v*` tags, so a pull request cannot test signing. After you merge a change to the signing setup, run **Build & Release** manually from `main` and wait for **Verify Windows signatures** to pass before you push a tag. Then delete the draft release it created.

To build on your own Windows machine without signing, run `pnpm build --no-sign`.

#### Verifying a signed build

```powershell
Get-AuthenticodeSignature ".\Dodo Payments_x.y.z_x64-setup.exe" | Format-List Status, SignerCertificate, TimeStamperCertificate
```

`Status` should be `Valid`, the subject should contain `O=Dodo Payments Inc`, and the issuer should start with `CN=Microsoft ID Verified`. Microsoft changes the issuing CA and the certificate often, so do not compare thumbprints.

> `TAURI_SIGNING_PRIVATE_KEY` is for the **updater plugin** only — not code signing.
>
> SmartScreen reputation is **not instant** with Artifact Signing (unlike old EV certs). The first few thousand downloads will still trigger SmartScreen warnings; reputation accrues automatically over time.

---

## Release Checklist

- [ ] Bump version in `package.json`, `tauri.conf.json`, `Cargo.toml`
- [ ] Test locally: app loads, tray, menus, offline page
- [ ] `git tag v1.0.0 && git push origin main --tags`
- [ ] CI completes with every job green → edit the GitHub Release draft
- [ ] Verify `latest.json` is present in the draft's assets (indicates updater signing worked)
- [ ] Publish — this makes the release visible to `/releases/latest/`, triggering auto-update for all existing installs. **Do not publish if the release is broken.**

---

## Quick Reference

| Action | Command |
|--------|---------|
| Dev | `pnpm dev` |
| Build | `pnpm build` |
| Regenerate icons | `pnpm icons` |
| Tag a release | `git tag v1.0.0 && git push origin v1.0.0` |
