# Microsoft 365 Administration Lab

A hands-on lab in a Microsoft 365 Business Premium tenant, practising the admin tasks a 1st-line IT support / service desk analyst handles every day: creating users, assigning licences and admin roles, and managing organisation, SharePoint and Teams settings.

## Lab Environment

| Component | Details |
|---|---|
| Subscription | Microsoft 365 Business Premium (trial) |
| Tenant | Trial tenant (`*.onmicrosoft.com`) |
| Admin portals | Microsoft 365 admin centre, Microsoft Entra admin centre, SharePoint admin centre, Teams admin centre |

---

## 1. Tenant Setup

I created a new Microsoft 365 tenant and signed in to the admin centre as the Global Administrator. The tenant is the organisation's private space in Microsoft's cloud. It holds all users, licences, domains and security settings.

![Admin centre home](screenshots/01-admin-centre-home.png)

## 2. Creating Users

I created user accounts in the **Microsoft Entra admin centre** (Users → New user), setting the user principal name, display name and an initial password.

![Create new user](screenshots/02-create-user.png)

I also created users from the **Microsoft 365 admin centre** (Users → Active users → Add a user), which assigns a licence in the same wizard.

![User added](screenshots/03-user-added.png)

![Active users](screenshots/04-active-users.png)

## 3. Assigning Admin Roles

From the user's **Assignments** tab, I assigned an admin role from the list of Entra **directory roles**.

![Directory roles](screenshots/05-directory-roles.png)

> **Least privilege:** in a real organisation, users should get the smallest role that does the job (e.g. *Helpdesk Administrator* for password resets, *Exchange Administrator* for mailboxes) rather than *Global Administrator*.

## 4. Licence Management

Under **Billing → Licences**, I checked available vs assigned licences for each subscription and assigned licences to users.

![Licences](screenshots/06-licences.png)

**Service desk relevance:** a common ticket is "I can't open Outlook / Teams". This is often caused by a **missing or wrong licence**, and the fix is assigning the correct one here.

## 5. Organisation Settings

I explored **Settings → Org settings**, where tenant-wide options such as multitenant collaboration and organisation profile details are managed.

![Org settings](screenshots/07-org-settings.png)

## 6. SharePoint Sharing Settings

In the **SharePoint admin centre**, I reviewed the active sites and the external sharing levels:

- **Anyone:** links work without signing in (least secure)
- **New and existing guests:** guests must sign in or use a code
- **Existing guests only**
- **Only people in your organisation:** no external sharing (most secure)

![SharePoint sites](screenshots/08-sharepoint-sites.png)

![SharePoint sharing](screenshots/09-sharepoint-sharing.png)

## 7. Teams Configuration

In the **Teams admin centre**, I reviewed meeting settings, such as whether anonymous users can join or interact with apps in meetings.

![Teams settings](screenshots/10-teams-settings.png)

---

## 8. Service Desk Scenarios

### Ticket: "I've forgotten my password"

In **Active users**, I selected the user and chose **Reset password**, ticking **"Require this user to change their password when they first sign in"** so only the user knows their new password.

![Password reset](screenshots/11-password-reset.png)

### Ticket: "I've got a new phone and can't do MFA"

In the **Entra admin centre** (Users → user → **Authentication methods**), I selected **Require re-register multifactor authentication**. At their next sign-in, the user is prompted to set up the Authenticator app again on the new phone.

![MFA reset](screenshots/12-mfa-reset.png)

### Ticket: Suspected compromised account

To stop an attacker straight away:

1. **Block sign-in** on the user so no new sign-ins are allowed
2. **Sign out of all sessions** to end any session that's already open
3. Reset the password, then unblock the user once it's safe

![Block sign-in](screenshots/13-block-sign-in.png)

![Sign out of all sessions](screenshots/14-revoke-sessions.png)

## 9. Shared Mailbox

I created a **shared mailbox** (e.g. `hr@`) in the admin centre. A shared mailbox lets a team share one inbox without needing its own licence.

![Create shared mailbox](screenshots/15-shared-mailbox.png)

I then gave a user permissions:

- **Read and manage (Full Access):** open the mailbox and work in it
- **Send as:** send emails that appear to come from the shared address

![Shared mailbox permissions](screenshots/16-shared-mailbox-permissions.png)

## 10. Leaver Process

When an employee leaves, the account is handled in this order so nothing is lost and access is removed:

1. **Block sign-in:** the leaver can no longer access anything
2. **Convert their mailbox to a shared mailbox:** keeps their emails without needing a licence
3. **Give the manager access** to the converted mailbox
4. **Remove the licence:** frees it up for the next starter and saves money

![Leaver: sign-in blocked](screenshots/17-leaver-blocked.png)

![Leaver: mailbox converted to shared](screenshots/18-leaver-convert-mailbox.png)

![Leaver: licence removed](screenshots/19-leaver-licence-removed.png)

## 11. Conditional Access: Require MFA

In **Entra → Protection → Conditional Access**, I created a policy that **requires MFA for all users** signing in to cloud apps. I excluded one emergency ("break-glass") admin account so the tenant can't be locked out by mistake.

![Conditional Access policy](screenshots/20-conditional-access.png)

---

## Skills Demonstrated

- Navigating the Microsoft 365, Entra, SharePoint and Teams admin centres
- Creating users and assigning licences
- Assigning admin roles using least privilege
- Password resets and MFA re-registration
- Responding to a compromised account (block sign-in, revoke sessions)
- Creating shared mailboxes and assigning Full Access / Send As
- Running a full leaver process
- Building a Conditional Access policy requiring MFA
- Reviewing SharePoint external sharing and Teams meeting policies

## Next Steps

- Message trace and Service health troubleshooting
- Groups: security group vs distribution list vs Microsoft 365 group
- Bulk user creation with PowerShell (Microsoft Graph)
