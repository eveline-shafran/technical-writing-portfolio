# Quillgate documentation

> Quillgate is a fictional product. I created this documentation as a personal project to practice a docs-as-code workflow with Markdown, GitHub, and GitBook.

Quillgate finds user accounts that have more access than they need. It connects to your identity provider, checks how each account is used, and shows you which ones to review first.

## How it works

1. **Connect.** You give Quillgate read-only access to your identity provider.
2. **Scan.** Quillgate compares the access each account has with how the account is used.
3. **Review.** You get a list of findings, each with the evidence behind it.

Quillgate never changes an account. You decide what to do with each finding.

## Key terms

| Term | Meaning |
| --- | --- |
| **Finding** | An account that Quillgate recommends you review. |
| **Evidence** | The facts that led to the finding, such as the last sign-in date. |
| **Confidence** | How complete the evidence is: high, medium, or low. |
| **Not checked** | Data that Quillgate could not see during the scan. |

## Where to go next

- **Review your first finding:** [Review an inactive admin account](review-inactive-admin.md)
- **Set up Quillgate:** [Connect your identity provider](connect-identity-provider.md)
- **Get findings from your own tools:** [List findings with the API](api-list-findings.md)
- **Fix a problem:** [Troubleshooting](troubleshooting.md)
