# Code Signing & Notarization Guide

## Why This Matters

| Without signing | With signing |
|----------------|-------------|
| Windows: "SmartScreen" blue warning on launch | No warning |
| macOS: "App can't be opened" / "unidentified developer" | Opens directly |
| Users may distrust the download | Professional, trusted |

---

## Windows — Code Signing (EV Certificate)

### Step 1: Purchase an EV Code Signing Certificate
- **DigiCert** — ~$400/yr — [digicert.com](https://www.digicert.com/signing/code-signing-certificates)
- **Sectigo** — ~$200/yr — [sectigo.com](https://sectigo.com/ssl-certificates-tls/code-signing)
- **SignPath** (open source free tier) — [signpath.io](https://signpath.io)

EV (Extended Validation) certificates require a physical USB hardware token.

### Step 2: Export to PFX
After receiving your certificate, export it as a `.pfx` file with a password.

### Step 3: Add GitHub Secrets
In your repository: **Settings → Secrets and variables → Actions → New repository secret**

| Secret Name | Value |
|-------------|-------|
| `WINDOWS_CERTIFICATE` | Base64-encoded `.pfx` file: `base64 -w 0 cert.pfx` |
| `WINDOWS_CERTIFICATE_PASSWORD` | Your PFX password |

### Step 4: Enable in GitHub Actions
In `.github/workflows/build.yml`, uncomment the Windows signing block and add to the Tauri action env:
```yaml
env:
  TAURI_SIGNING_PRIVATE_KEY: ${{ secrets.WINDOWS_CERTIFICATE }}
  TAURI_SIGNING_PRIVATE_KEY_PASSWORD: ${{ secrets.WINDOWS_CERTIFICATE_PASSWORD }}
```

Also update `tauri.conf.json`:
```json
"windows": {
  "certificateThumbprint": null,
  "digestAlgorithm": "sha256",
  "timestampUrl": "http://timestamp.digicert.com"
}
```

---

## macOS — Code Signing + Notarization

### Requirements
- Apple Developer account: **$99/year** at [developer.apple.com](https://developer.apple.com/programs/)

### Step 1: Create Certificates in Xcode / Developer Portal
1. Log in to [developer.apple.com/account](https://developer.apple.com/account)
2. Go to **Certificates, IDs & Profiles**
3. Create a **"Developer ID Application"** certificate
4. Download and install it in Keychain Access
5. Export as `.p12` with a password

### Step 2: Create an App-Specific Password
1. Go to [appleid.apple.com](https://appleid.apple.com)
2. Security → Generate App-Specific Password
3. Label it "SARA GitHub Actions"

### Step 3: Add GitHub Secrets

| Secret Name | Value |
|-------------|-------|
| `APPLE_CERTIFICATE` | Base64-encoded `.p12`: `base64 -w 0 cert.p12` |
| `APPLE_CERTIFICATE_PASSWORD` | Your `.p12` password |
| `APPLE_SIGNING_IDENTITY` | `Developer ID Application: Your Name (TEAMID)` |
| `APPLE_ID` | Your Apple ID email |
| `APPLE_PASSWORD` | App-specific password from step 2 |
| `APPLE_TEAM_ID` | Your 10-char team ID from developer portal |

### Step 4: Enable in build.yml
Uncomment all macOS signing lines in `.github/workflows/build.yml`.

### Step 5: Add entitlements
Create `sara-desktop/src-tauri/entitlements.plist`:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>com.apple.security.cs.allow-jit</key><true/>
  <key>com.apple.security.cs.allow-unsigned-executable-memory</key><true/>
  <key>com.apple.security.network.client</key><true/>
  <key>com.apple.security.files.user-selected.read-write</key><true/>
</dict>
</plist>
```

Update `tauri.conf.json`:
```json
"macOS": {
  "minimumSystemVersion": "12.0",
  "entitlements": "./entitlements.plist",
  "signingIdentity": null
}
```

---

## Linux — No Signing Required
Linux AppImages and .deb packages do not require code signing. Users may need to `chmod +x` the AppImage.

---

## Cost Summary

| Platform | Certificate | Annual Cost |
|----------|-------------|-------------|
| Windows (EV) | Sectigo EV | ~$200 |
| macOS (Developer ID) | Apple Developer Program | $99 |
| Linux | Not required | $0 |
| **Total** | | **~$300/year** |

---

## Testing Signing Locally (Windows)

```powershell
# Check if signtool is available
signtool.exe verify /pa /v "SARA_1.0.0_arm64-setup.exe"

# Sign manually with your PFX
signtool.exe sign /f cert.pfx /p password /fd sha256 /tr http://timestamp.digicert.com /td sha256 "SARA_1.0.0_arm64-setup.exe"
```
