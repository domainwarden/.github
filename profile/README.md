# domainwarden

**Did the web address of a Stellar project change, and does the project know?**

If somebody takes over a web address, the site can look the same and send your money elsewhere. We remember what an address looked like and report what changed.

**See it live: [domainwarden.github.io/web](https://domainwarden.github.io/web/)**

## Repositories

| Repository | Kind | What it does |
|---|---|---|
| [domainwarden](https://github.com/domainwarden/domainwarden) | Go | Reads public records and compares them with the last good reading |
| [web](https://github.com/domainwarden/web) | TypeScript | The public site |
| [alerts](https://github.com/domainwarden/alerts) | Go | Tells a project about a change |

## Where we are

Ten well-known addresses are checked every six hours. Certificates are not watched yet, and the alerts are not running anywhere.

Projects change their settings for good reasons. We never say that a site was hacked, and we contact the project first about a serious change.

## Help us

Start with [domainwarden](https://github.com/domainwarden/domainwarden): the README takes you to a first result in a few minutes, without an account or a key. Then choose a [good first issue](https://github.com/domainwarden/domainwarden/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22). Each one says which files to change and when the work is done.

Everything here is open source under the Apache License 2.0 and is not an official Stellar project.
