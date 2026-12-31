# Connect your identity provider

Connect your identity provider so that Quillgate can find accounts with more access than they need. Quillgate gets read-only access and never changes an account.

## Before you begin

You need:

- The **Admin** role in Quillgate
- An admin account in your identity provider that can approve permissions

## Connect the provider

1. In Quillgate, go to **Settings > Connections**.
2. Select **Add connection**.
3. In the **Provider** list, select your identity provider.
4. Select **Connect**. The provider's sign-in page opens.
5. Sign in with your admin account.
6. Review the permissions, and then approve them. You return to Quillgate.

When the connection is ready, its status is **Connected**.

## Permissions

All permissions are read-only.

| Permission | Why Quillgate needs it |
| --- | --- |
| User accounts | To list the accounts to check |
| Admin roles | To find accounts with admin access |
| Sign-in history | To find accounts that are no longer used |

## If the status is Limited access

At least one permission is missing, so scan results may be incomplete. Select **Reconnect**, and then approve all the permissions.

## Next steps

1. On the **Connections** page, select **Run scan**.
2. When the scan finishes, [review an inactive admin account](review-inactive-admin.md).
