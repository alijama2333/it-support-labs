# Active Directory Home Lab: LAB.local

A Windows Server 2022 domain built from scratch in VirtualBox. I used it to practise the Active Directory tasks a 1st-line IT support / service desk analyst handles every day: user accounts, password resets, lockouts, disabled and expiring accounts, security groups, file share permissions and mapped drives.

## Lab Environment

| Component | Details |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Domain Controller | `DC01`: Windows Server 2022 Standard (Evaluation) |
| Client | `W82`: Windows 11 |
| Domain | `LAB.local` |
| Lab network | VirtualBox Host-Only, `192.168.56.0/24` |
| Internet | Second adapter on NAT |
| DC IP | `192.168.56.10` (static) |

---

## 1. Network Setup

Each VM has two adapters: **NAT** for internet access and **Host-Only** for the private lab network. The host-only network uses VirtualBox's DHCP server to hand out addresses from `.101` to `.254`.

![Host-only network](screenshots/01-host-only-network.png)

A domain controller needs a fixed address, so I gave DC01 a **static IP of 192.168.56.10**. Its DNS points at itself because it is the DNS server for the domain.

![DC static IP](screenshots/02-dc-static-ip.png)

## 2. Installing Active Directory

I renamed the server to **DC01** and used Add Roles and Features to install **Active Directory Domain Services**, **Group Policy Management** and the RSAT admin tools. I then promoted it to a domain controller and created a new forest called **LAB.local**.

![AD DS install](screenshots/03-adds-install.png)

## 3. Organisational Units and Users

I created OUs to keep the directory organised, with **Accounts** for users and **Groups** for security groups. "Protect container from accidental deletion" was left ticked.

![Create OU](screenshots/04-create-ou.png)

I created user accounts in the Accounts OU using a **first initial + surname** naming standard (e.g. `pjohnson@LAB.local`).

![New user](screenshots/05-new-user.png)

New starters get a temporary password, with **"User must change password at next logon"** ticked so only the user knows their real password.

![New user password options](screenshots/06-new-user-password-options.png)

![Users in Accounts OU](screenshots/07-users-in-accounts-ou.png)

## 4. Joining a Client to the Domain

On the Windows 11 client, I pointed the preferred DNS server at the DC (`192.168.56.10`). Without this, the client can't find `LAB.local`.

![Client DNS](screenshots/08-client-dns.png)

The client (`W82`) started in a workgroup. I joined it to LAB.local through **System Properties → Change**, then restarted it.

![Client before join](screenshots/09-client-before-join.png)

After the join, the computer object appeared in AD.

![Client in Computers](screenshots/10-client-in-computers.png)

---

## 5. Service Desk Scenarios

These are the most common Active Directory tickets on a service desk.

### Ticket: "I've forgotten my password"

I found the user with **Find Users, Contacts and Groups**.

![Find user](screenshots/11-find-user.png)

I reset the password and ticked **"User must change password at next logon"**.

![Reset password](screenshots/12-reset-password.png)

![Password changed](screenshots/13-password-changed.png)

### Ticket: "My account is locked"

After too many failed sign-ins, the Account tab shows the account as **locked out on the domain controller**.

![Account locked](screenshots/14-account-locked-out.png)

I ticked **Unlock account** and applied the change.

![Unlock account](screenshots/15-unlock-account.png)

### Ticket: Leaver / returning user

When a user leaves, their account is **disabled**, not deleted, so their data and group memberships are kept.

![Account disabled](screenshots/16-account-disabled.png)

When they come back, the account is re-enabled.

![Enable account](screenshots/17-enable-account.png)

### Ticket: Contractor or temp with a fixed end date

I set an **account expiry date** so the account stops working automatically on the last day of the contract.

![Account expiry](screenshots/18-account-expiry.png)

---

## 6. Security Groups

I created a **Global / Security** group for each department: **Finance, IT, Marketing and HR**.

![Security groups](screenshots/19-security-groups.png)

I added users to the group for their department. Here, Patricia Johnson was added to **HR**.

![User added to HR](screenshots/20-user-added-to-hr.png)

## 7. Shared Folders and Permissions

I created department folders on the server under `C:\Shares`.

![Shares folders](screenshots/21-shares-folders.png)

I shared the HR folder using Advanced Sharing. **Share permissions** were set wide (Everyone: Full Control) …

![Share permissions](screenshots/22-share-permissions.png)

… and access was locked down with **NTFS permissions** instead. The **HR group has Modify**, so only HR staff can open and edit the files. This follows the standard practice of keeping share permissions open and using NTFS for the real access control.

![NTFS permissions](screenshots/23-ntfs-hr-modify.png)

## 8. Mapping a Network Drive

On the client, I mapped **H:** to `\\LAB.LOCAL\HR` with "Reconnect at sign-in" ticked.

![Map network drive](screenshots/24-map-network-drive.png)

The HR share now opens from the H: drive.

![Mapped drive working](screenshots/25-mapped-drive-working.png)

---

## Skills Demonstrated

- Installing and configuring AD DS and promoting a domain controller
- Static IP and DNS configuration for a domain
- Joining a Windows 11 client to a domain
- User account lifecycle: create, reset, unlock, disable/enable and expire
- OU structure and naming standards
- Security groups and group membership
- File share and NTFS permissions using group-based access
- Mapping network drives

## Next Steps

- Group Policy (password/lockout policy, drive mapping by GPO)
- A ticketing system project that logs these scenarios as real tickets
- Microsoft 365 / Entra ID
