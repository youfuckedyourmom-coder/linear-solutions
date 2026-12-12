# Linear Solutions

This is a repository of small, agile, purpose-built solutions created by Linear. These are intended as starting points to help you bring more functionality to your Linear Workspace and not as full integrations or features. Please use these knowing that they are generally experimental in nature and may have bugs or unintended impacts on your Workspace.

Each folder has its own README explaining what the solution does and how to set it up.

## Ownership and maintenance

These solutions are provided as-is. Once you adopt one, your team owns it: you are responsible for adapting, hosting, securing, and maintaining the code, and for improving it to fit your needs.

Linear will not update or maintain these solutions for you, including keeping them working as Linear's API or your other tools change. Test them on a sandbox workspace or a small team before relying on them.



issue:

# Summary: ServiceNow–Linear Connector & Proton Address Check

## 1. `LinearClient.js` Overview
A **ServiceNow Script Include** that connects ServiceNow incidents with Linear issues for engineering escalations.

* **Authentication:** Supports OAuth (`client_credentials`, stored in `sys_properties` and auto-refreshed 24 hours before expiry) with a fallback to a static API key (`linear.api_key`).
* **GraphQL Client (`gql`):** Queries `https://api.linear.app/graphql` and retries once on a `401` by forcing an OAuth token refresh.
* **Webhook Security (`verifyWebhook`, `isFresh`):** Validates HMAC-SHA256 signatures (`Linear-Signature`) using constant-time comparison and rejects payloads older than 60 seconds.
* **Incident & Issue Sync:**
  * `linkIncident`: Attaches the ServiceNow incident URL to the Linear issue.
  * `createSupportThread`: Creates a dedicated comment thread (`**Support thread · ServiceNow <number>**`) separating support replies from internal engineering notes.
  * `customerFor` / `addCustomerRequest`: Matches a Linear Customer via incident company, caller email domain, or `linear.default_customer`, and logs a `CustomerNeed`.
  * `holdForEngineering` / `reopen`: Updates the ServiceNow incident state in memory (`On Hold` vs. `In Progress`) without calling `gr.update()`.

---

## 2. Why `proton` Appears in the Code
* `customerFor()` uses a regex to strip public/free email domains (`gmail`, `outlook`, `yahoo`, `proton`, `protonmail`, etc.) so personal email addresses aren't registered as corporate customer domains in Linear.

---

## 3. Troubleshooting "Redirected Access" on `assistant.myai@proton.me`
Depending on where the notice appears, check the following:

1. **Email Forwarding / Aliases:** Review **Proton Settings → Forward and auto-reply**, **Filters**, and **Proton Pass / SimpleLogin** aliases for unexpected routing rules.
2. **Account Security:** Check **Settings → Security and privacy → Active sessions**, revoke unfamiliar sessions, update the password, and verify **2FA** is enabled.
3. **App / OAuth / Browser Redirects:** If seen inside a script or integration, check for HTTP `301`/`302` redirects, OAuth callback URLs, or proxy routing.
