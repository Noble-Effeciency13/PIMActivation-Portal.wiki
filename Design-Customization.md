The self-hosted PIMActivation Portal includes runtime corporate branding capabilities. You can customize the portal with your company's logo, browser favicons, corporate color schemes (with Dark, Light, and High Contrast mode overrides), and custom enterprise navigation links in the header.


Example:

<img width="1159" height="367" alt="image" src="https://github.com/user-attachments/assets/db25634b-9551-4bb9-8820-e84d4f02357e" />

---

## 1. Overview & Architecture

Branding configuration is entirely decoupled from the application code. It is stored as a JSON configuration file (`config.json`) and asset files in a private Azure Storage blob container named `branding`.

During self-hosted deployment or redeployment:
1. The deployment script checks the storage account container `branding`.
2. It synchronizes any custom `config.json` and image assets directly into the portal's `/branding/` web directory.
3. The portal dynamically loads the branding at the next deployment

---

## 2. Configuration File Structure (`config.json`)

To configure branding, create a file named `config.json`. You can link to `branding.schema.json` to enable IntelliSense autocompletion and validation in VS Code.

> **Tip:** The configuration parser supports JSON with comments (`//` and `/* */`).

```json
{
  "$schema": "./branding.schema.json",

  // Organization name used for logo alt text, tooltips, and fallback text
  "companyName": "Contoso Enterprise",

  // Custom logo assets (SVG, PNG, WebP)
  "logo": {
    "light": "/branding/logo-light.svg",
    "dark": "/branding/logo-dark.svg",
    "favicon": "/branding/favicon.svg",
    "height": "28px"
  },

  // Corporate theme palette (HEX, RGB, or HSL)
  "theme": {
    "primaryColor": "#0078D4",
    "accentColor": "#00B7C3",

    // Optional Dark Mode color overrides
    "dark": {
      "backgroundColor": "#0f0f0f",
      "navBackgroundColor": "#1a1a1a",
      "navTextColor": "#ffffff"
    },

    // Optional Light Mode color overrides
    "light": {
      "primaryColor": "#005A9E",
      "accentColor": "#0078D4",
      "backgroundColor": "#f8f9fa",
      "navBackgroundColor": "#ffffff",
      "navTextColor": "#1a1a1a"
    },

    // Optional High Contrast Mode color overrides
    "contrast": {
      "primaryColor": "#ffff00",
      "accentColor": "#00ffff",
      "backgroundColor": "#000000",
      "navBackgroundColor": "#000000",
      "navTextColor": "#ffffff"
    }
  },

  // Optional: Up to 3 custom header navigation buttons
  "navigation": [
    {
      "label": "IT Helpdesk",
      "url": "https://helpdesk.contoso.com",
      "icon": "help",
      "target": "_blank"
    },
    {
      "label": "Security Wiki",
      "url": "https://wiki.contoso.com/security",
      "icon": "shield",
      "target": "_blank"
    },
    {
      "label": "Intranet",
      "url": "https://intranet.contoso.com",
      "icon": "home",
      "target": "_blank"
    }
  ]
}
```

---

## 3. Available Navigation Link Icons

You can add up to **3** custom enterprise navigation buttons in the top header. The `icon` property accepts any of the following values:

| Icon Key | Description | Best For |
|---|---|---|
| `help` | Question mark inside a circle | IT Helpdesk, Support tickets, FAQ |
| `shield` | Security shield | Security operations, PIM policy documentation |
| `home` | House icon | Company intranet, Employee portal |
| `book` | Open book icon | Internal wiki, Knowledge base, Runbooks |
| `link` | Chain link icon | General internal portals or bookmarks |
| `phone` | Phone handset | On-call directory, Emergency contacts |
| `info` | Information circle | Service status page, Announcements |
| `star` | Favorite star | Featured corporate links |
| `external` | Arrow pointing out *(default)* | Any general external resource |

---

## 4. How to Upload Branding to Azure Storage

All branding assets live in the private storage account provisioned by the Bicep template (named `stpimact<suffix>`).

### Step 1: Locate your storage account
Find the storage account name in the deployment outputs:
```powershell
$storageAccount = "stpimactxxxx" # Output: brandingStorageAccountName
```

### Step 2: Upload assets to the `branding` container
Upload your `config.json` along with your logo files (`logo-light.svg`, `logo-dark.svg`, `favicon.svg`) to the `branding` blob container:

#### Using Azure CLI:
```bash
# Upload config.json
az storage blob upload \
  --account-name "stpimactxxxx" \
  --container-name branding \
  --name config.json \
  --file ./config.json \
  --auth-mode login \
  --overwrite

# Upload logo assets
az storage blob upload-batch \
  --account-name "stpimactxxxx" \
  --destination branding \
  --source ./branding-assets \
  --auth-mode login \
  --overwrite
```

#### Using Azure Portal:
1. Open the Azure Portal and navigate to your resource group.
2. Select the storage account named `stpimact...`.
3. Under **Data storage**, select **Containers** → **`branding`**.
4. Click **Upload** and upload your `config.json` and image files.

### Step 3: Trigger a redeploy or portal sync
Run an incremental deployment of your Bicep/ARM template (or rerun the deployment script) to sync the latest branding assets to the Static Web App.
