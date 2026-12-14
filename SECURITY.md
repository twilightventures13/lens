# Security policy

Last updated 14 December 2026.

Twilight Ventures makes file viewers for developer tools: the Lens plugins for JetBrains IDEs, the three VS Code extensions (JSONL Lens, Parquet Lens, Log Lens), and the two Atlassian apps (Lens File, Log, & Attachment Viewer for Confluence and Lens File, Log, & Attachment Viewer for Jira). This page says how we handle security for those products and how to reach us about a security problem.

## Security issues and incidents

Write to security@twilightventures.dev. The mailbox is checked through the day; we answer within three business days and keep you informed until the fix ships. Please include the product and its version, the file or the steps that show the problem, and what you saw. We ask for 90 days to fix an issue before details are published, and we will say so if we need less. The fix is noted in the release notes of the version that carries it, with credit to the reporter if they wish.

Should an incident touch customer data, or should a publishing account or key of ours be compromised, we raise a P1 ticket with Atlassian Marketplace support within 24 hours of learning of it for the Forge apps, and write to the JetBrains Marketplace or the two VS Code stores the same day for the plugins; we keep those tickets updated while we contain the problem.

The affected version is replaced. On Forge that is a new version, which installed sites receive as Atlassian rolls it out, or once the site admin approves it when the version asks for new permissions. The two VS Code stores get an updated extension, and on the JetBrains Marketplace the bad version is hidden first and a fixed one follows.

Customers who were affected hear from us within 72 hours of the moment we learned of the incident, by mail to the technical contact on each license where the store gives us one, and through a notice on the listing and in the release notes. The notice says what happened, which data was involved and what we changed.

## What the products do with your data

The two Atlassian apps run on Atlassian Forge. They have no backend of their own and make no request to any server outside Atlassian: each app reads the attachment bytes through the Confluence or Jira product API with the viewing user's own permissions and renders them in the browser. Neither app keeps a copy of an attachment anywhere. Your browser keeps the theme, the ids of the attachments you open and the text of the searches you run (two hundred of each at most, behind the counts the trial notice shows), whether the trial notices and the one review prompt have been shown and your answer to it, and, in Confluence, the tab and the search you left each file on; none of it is sent anywhere, and the Confluence macro keeps its own settings in the page it sits on. The scopes are read scopes only (read:page:confluence and read:attachment:confluence for Confluence; read:jira-work for Jira).

The JetBrains plugins and the VS Code extensions read files on your machine and send no file contents anywhere. The IDE handles the JetBrains plugins' license. From version 1.2.7, the DuckDB engine inside DuckDB Lens fetches nothing from the internet by itself; an INSTALL statement typed into the SQL console is the user's call. The VS Code extensions call Polar, the store that sells their licenses, for the key's activation, its weekly check and its release, and nothing else. A link a product offers, such as the review page or the issue reporter, opens in your browser only when you click it.

## Vulnerability management

We test every release, and check its third-party components against the published security advisories, before it ships.

We fix confirmed vulnerabilities on the schedule the Atlassian Marketplace sets for cloud apps (https://developer.atlassian.com/platform/marketplace/security-bugfix-policy/), on every product: critical within 10 days, high within 4 weeks, medium within 12 weeks, low within 25 weeks, and sooner when we can. A fix ships as a new version on the same marketplace.

## Security controls

- A security defect goes ahead of everything else in the queue.
- Every publishing account uses multi-factor authentication.

## Supported versions

We support the newest published version of each product. The Forge apps update on the Atlassian side; the IDE plugins update through the IDE.
