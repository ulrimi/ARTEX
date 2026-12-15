# Publication privacy

## Before posting or committing

- **Public issues.** Describe the symptom, expected result and version in your own
  words. Use fictional examples. Keep commands, logs, screenshots, configuration,
  transcripts, traffic and attachments out of public reports.
- **Security or privacy concerns.** Follow the [private reporting guidance](../SECURITY.md#reporting-a-vulnerability).
  Check the repository name before sharing anything. If a private channel for this
  fork is unavailable, keep the details private.
- **Commits and pull requests.** Review the title, message, author and committer
  addresses, file list and full diff. Check for personal details, private paths,
  internal addresses, credentials and real task data. Choose an address you intend
  to publish, such as your own GitHub no-reply address.
- **Media.** Check both the visible content and embedded metadata. Confirm permission
  to publish names and identifiers, and preserve required attribution.

Keep private exports outside the checkout. The [Git exclusions](../.gitignore)
cover common filenames for logs, transcripts, traffic exports and backups.
They do not cover arbitrary filenames, existing tracked files, forced additions,
attachments or files shared outside Git.

## Review on 15 December 2026

The baseline was `8c55312f`. Local pattern checks covered 2,949 reachable commits
and 10,676 distinct file contents. A separate Gitleaks scan covered the working
tree and reported scanning 1,891 commits. The review also covered metadata in
20 tracked media files. It did not inspect the visible contents of screenshots,
remote issues, CI artifacts or other copies of the repository.

| Finding | Disposition |
| --- | --- |
| Three commits contain a direct contributor email address. | History was preserved. The local Git setting for future commits in the reviewed clone uses that contributor's existing no-reply address. Other clones have their own settings. |
| The dashboard image contains an author field and embedded identifiers. | The image matches upstream revision `62841c20` byte for byte. The attribution was preserved. Permission to republish those fields remains unverified. |
| Public support materials requested detailed diagnostic output. | The form and guides now ask for a short summary. The fork's private reporting feature was not verified online. |
| A redacted Gitleaks scan flagged 27 matches in the working tree and 32 in Git history. | The two sets overlap. All matches came from upstream files. Examples include test fixtures, mock data and a revision identifier. No live credential was confirmed or tested. |

The Git exclusion checks used 28 representative private paths and 17 paths that
must remain visible. All matched the expected result and no tracked file matched
the exclusions. Pattern checks can miss sensitive information.

## Deployment remains unverified

**Keep ARTEX stopped on this workstation.** This review did not run the project,
install dependencies, inspect container images or test a VM. The application and
its execution permissions are unchanged.

The [workstation assessment](SECURITY-ASSESSMENT.md#priorities) still applies.
Before any future VM evaluation, the following questions remain open.

- What evidence ties the exact software and images to the reviewed source?
- What prevents a process with Docker engine access from reaching trusted workloads,
  personal files and credentials?
- Which external services could receive task data, and who has approved that sharing?
- What independent controls limit access if an agent disregards instructions?
- Who can read retained tasks, recordings and backups, and how long are they kept?

This review establishes no runtime containment or deployment approval.
