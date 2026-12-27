# Review an inactive admin account

An admin account that nobody uses is a risk: if someone steals its password, the misuse can go unnoticed. This guide shows you how to check a finding and decide what to do.

## Before you begin

You need:

- The **Reviewer** role in Quillgate
- At least one completed scan

## Review the finding

1. In the side menu, select **Findings**.
2. In the **Type** filter, select **Inactive admin**.
3. Select a finding to open it.
4. Under **Evidence**, check the last sign-in date and the admin roles.
5. Under **Not checked**, see whether any data was missing from the scan.
6. Select a decision:
   - **Remove access** if the account no longer needs its admin roles.
   - **Keep access** if the account is still needed. Enter a reason.
   - **Ask the owner** if you are not sure. Quillgate emails the account owner.

The finding moves to **Reviewed**, or to **Waiting for owner** if you asked the owner.

> **Important:** **Remove access** records your decision only. To complete the change, remove the roles in your identity provider.

## How to read the confidence level

| Level | What it means | What to do |
| --- | --- | --- |
| **High** | All the data Quillgate needs was available. | Decide based on the evidence. |
| **Medium** | Some supporting data was missing. | Read **Not checked** before you decide. |
| **Low** | Important data, such as sign-in history, was missing. | Confirm with the account owner first. |

Confidence describes how complete the evidence is. It does not tell you how serious the risk is.

## Related pages

- [List findings with the API](api-list-findings.md)
- [Troubleshooting](troubleshooting.md)
