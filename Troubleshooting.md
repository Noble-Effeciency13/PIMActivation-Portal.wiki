# Troubleshooting

Common issues for the first public release. If your problem isn't here, check the [FAQ](FAQ.md), search [open issues](https://github.com/Noble-Effeciency13/PIMActivation-Portal/issues), or [file a bug report](https://github.com/Noble-Effeciency13/PIMActivation-Portal/issues/new?template=bug_report.yml).

## Sign-in and authentication

### Blank app shell after sign-in

The SPA loaded but MSAL has no valid configuration. Most common causes:

- **Self-hosted deployment with placeholders left in place.** The deployment script's "verifying injection" step should have caught this. Re-run the deployment with the same parameters.
- **Wrong tenant.** You are signed in to a tenant where the app registration doesn't exist. Sign out, then sign in again and pick the right account.
- **Strict third-party-cookie settings or browser extensions** blocking `login.microsoftonline.com`. Disable extensions for the portal origin or try a different browser to confirm.

### "AADSTS500113: No reply address is registered for the application"

The redirect URI on your app registration doesn't match the deployed portal URL. Add the SWA URL (and your custom domain, if any) under **Authentication** → **Single-page application** in the app registration. The Bicep deployment outputs the exact URIs in `redirectUris`.

### "AADSTS65001: The user or administrator has not consented to use the application"

Your tenant requires admin consent. An administrator must grant tenant-wide consent — use the `adminConsentUrl` output from the self-hosted deployment, or visit `https://login.microsoftonline.com/<tenant>/adminconsent?client_id=<client-id>` for the multi-tenant managed app.

### "interaction_in_progress" errors in the console

A previous interactive flow didn't clean up — usually because a redirect was interrupted. Close the tab, reopen the portal, and sign in again. If it persists, clear the portal origin's `sessionStorage` from DevTools → Application.

## Roles and policy

### No eligible roles appear

- You may genuinely have no eligibilities in the current tenant. Switch tenants from the header.
- Some directories restrict `Policy.Read.All` or `RoleManagement.ReadWrite.Directory`. Ask an administrator to grant tenant-wide admin consent.
- For Azure Resource roles, your account must be able to enumerate role assignments at the tenant root via `asTarget()`. Most directories allow this for any signed-in user, but custom RBAC restrictions can block it.

### A role I expect is missing

- Check the **Active Roles** tab — it might already be active.
- Toggle **Show already-active roles in eligible** in Settings to confirm.
- Check the **type filter pills** at the top of each table; a plane may be filtered out.

### Policy matrix is missing or incomplete

The 30-minute policy cache may be stale. Click **Refresh** in the header to invalidate both the role and policy caches and re-fetch.

## Activation

### `403` when activating

Almost always one of:

- The role policy requires an auth context that hasn't been satisfied. Open the role policy in Entra and check **Activation requirements**. The portal should detect this; if it doesn't, please file a bug.
- The role requires approval and the request was rejected by an approver.
- A Conditional Access policy unrelated to PIM (e.g. requiring a compliant device) is blocking the activation request itself. The browser DevTools Network tab will show the underlying claims challenge.

### Activation succeeds but role doesn't appear in Active Roles

- The role likely requires approval and is in **Pending** state — check the activity drawer.
- Click **Refresh** in the header to force a fresh fetch.

### `401` with `insufficient_claims` in the network tab

This is normal — the portal handles it by stepping up authentication and threading the new claims into the rest of the operation. If it loops or fails, file a bug with the offending request URL and the decoded claims challenge.

### Pending approval never resolves on its own

The portal does not currently poll for approval state. Refresh manually after your approver acts.

## Self-hosted deployment

### Deployment script errors with "ERROR: portalSourceArchiveUrl downloaded successfully, but the ZIP does not contain Portal/index.html"

Your supplied archive doesn't contain a `Portal/` folder at the expected depth. Verify the archive structure: `find` should locate `Portal/index.html` within four directory levels of the ZIP root.

### Deployment script errors fetching from a private branch

GitHub returns `404` to unauthenticated downloads of private repositories. Either deploy from a public branch with `portalSourceBranch`, or build a ZIP and host it on a publicly reachable URL (e.g. a Blob with a short-lived SAS) and pass it as `portalSourceArchiveUrl`.

### Deployment finishes with a Microsoft Graph permission warning

The deployment identity could not update the app registration. Add the `redirectUris` output manually under **Authentication** → **Single-page application**.

### Deployment fails after a previous failed run with "ResourceFileShare ... Sharing violation"

The fix is already built in — each run uses a fresh resource name driven by `deploymentScriptRunId`. Just rerun the template; the new run gets a new resource name automatically.

### Custom domain shows a redirect mismatch after binding

After binding the domain on the SWA, make sure the same domain is listed under your app registration's SPA redirect URIs. The deployment script attempted to add it; if the attempt failed, add it manually.

## Browser quirks

### Favicon doesn't change after a sync

Browser favicon caches are sticky. Open in a private window or fully clear site data for the portal origin to validate.

### Theme doesn't follow OS preference

Once you pick a theme explicitly in Settings, that overrides the OS preference. Choose **System** to restore auto-detect.

### Tokens disappear on tab refresh

That's by design. Tokens live in `sessionStorage`, which survives reload but not tab close. If MSAL silent acquisition fails after a long break, you'll be redirected to sign in again.

## Performance

### Roles take a while to appear after sign-in

Entra and Group calls render first; Azure Resource calls usually arrive shortly after. In tenants with many subscriptions and many resource roles, ARM enumeration can take several seconds. Subsequent visits are faster because of the per-tenant role cache.

### Many `429` responses in DevTools during activation

The Graph batch engine handles `429` by honoring `Retry-After` and applying exponential backoff. Brief bursts are normal. If they persist or the operation fails, your tenant may be applying aggressive throttling — file a bug with the captured `429` response headers.
