# IT Service Desk Ticketing Project

I built a service desk in **Jira Service Management** and took a ticket through its full lifecycle, from the user's first request to confirmed fix and closure. The fix was carried out in my own [Active Directory Home Lab](../ad-home-lab/) and tested from the user's side on a domain-joined Windows 11 client, so the ticket shows real work rather than just status changes.

## Tools

| Tool | Used for |
|---|---|
| Jira Service Management (free plan) | Portal, queues, request types, workflow and SLAs |
| Windows Server 2022 / Active Directory | Password reset and account changes on DC01 |
| Windows 11 client (W82) | Testing the fix as the user |

---

## Phase 1: Service Desk Setup

### Step 1: Created the service space

I created a service space called **IT Service Desk** using the IT service management template.


<img width="1038" height="484" alt="IMG_3117" src="https://github.com/user-attachments/assets/1f26cc37-3d65-4e29-ae1c-9caacf9fec3d" />

### Step 2: Queues

I used the default queues (**All open**, **Assigned to me**, **Open tasks**) so new requests land in one place and I can see what's mine.

<img width="1057" height="478" alt="IMG_3118" src="https://github.com/user-attachments/assets/66de750c-522b-478c-949c-5cac62461667" />


### Step 3: Request types

Request types decide what users can ask for and which workflow the ticket follows. I reviewed types such as **Password Reset**, **Fix an account problem** and **Onboard new employees**, and how they're grouped in the portal.

![Request types](screenshots/03-request-types.png)<img width="1057" height="494" alt="IMG_3119" src="https://github.com/user-attachments/assets/be8c7b2e-548e-49b1-b8e6-d67b2ea3c946" />


### Step 4: Customer portal

This is what users see when they raise a request. Clear categories mean tickets arrive with the right request type, so they don't need re-routing.

![Customer portal](screenshots/04-customer-portal.png)<img width="1067" height="596" alt="IMG_3120" src="https://github.com/user-attachments/assets/cc6f6e66-c38c-4cde-8db4-71275cf9c9eb" />


### Step 5: Workflow

The ticket follows an ITIL-style workflow:

**To Do → In Progress → Pending → Resolved → Closed**

- **In Progress:** I'm actively working on it.
- **Pending:** waiting on the user, so the SLA clock pauses and doesn't count against the desk.
- **Resolved / Closed:** the fix has been confirmed by the user.

![Workflow](screenshots/05-workflow.png)<img width="1061" height="481" alt="IMG_3121" src="https://github.com/user-attachments/assets/da0f69eb-be01-4e01-a01f-537828462a73" />


---

## Phase 2: Ticket ITSD-1, Password Reset

**The problem:** Sam Taylor can't sign in to their computer because their password has expired.

### Step 6: Request raised

Sam raised a **Password Reset** request through the portal. It arrived in the queue and I assigned it to myself.

![Ticket logged](screenshots/06-ticket-logged.png)<img width="1061" height="481" alt="IMG_3121" src="https://github.com/user-attachments/assets/f9817e90-9cc5-4826-b694-ff93b31193f3" />


### Step 7: Triage and identity check

I moved the ticket to **In Progress** and added an internal note. I always verify identity before resetting a password, because a fake reset request is one of the most common ways attackers try to take over an account.

> *Internal note:* User reports they cannot sign in due to an expired password. Identity verified. Proceeding to reset the password in Active Directory.

![In progress with internal note](screenshots/07-in-progress-note.png)
<img width="1061" height="472" alt="IMG_3122" src="https://github.com/user-attachments/assets/448a40ff-a2f2-4a8f-b521-1bcac8723372" />

### Step 8: Fix in Active Directory

On DC01, I found Sam's account in **Active Directory Users and Computers**, set a temporary password and ticked **User must change password at next logon**, so only Sam knows the final password.

![Password reset in AD](screenshots/08-ad-password-reset.png)<img width="1054" height="465" alt="IMG_3123" src="https://github.com/user-attachments/assets/4855384e-2b0e-4fc3-b59b-dd66891f9e1b" />


### Step 9: Documented the fix

I added a second internal note so anyone picking up the ticket can see exactly what was done.

> *Internal note:* Password reset in ADUC. "User must change password at next logon" enabled. Account not locked. Awaiting user confirmation.

![Internal note after fix](screenshots/09-note-after-fix.png)<img width="1055" height="534" alt="IMG_3124" src="https://github.com/user-attachments/assets/fd6a535f-6a7d-4575-8bd8-6d641e0c2b6f" />


### Step 10: Updated the user and set to Pending

I replied to Sam in plain English and set the ticket to **Pending** while waiting for them to confirm. The temporary password was **given over the phone, never written in the ticket**.

> *Reply to customer:* Hi Sam, your password has been reset. Sign in with the temporary password I gave you over the phone, and you'll be asked to set a new one. Please reply here once you're signed in.

![Reply and Pending](screenshots/10-pending-reply.png)<img width="1052" height="560" alt="IMG_3125" src="https://github.com/user-attachments/assets/b64a9a90-d017-4aa5-b886-5dcc4a526991" />


---

## Phase 3: Verification and Closure

### Step 11: Tested the fix as the user

I signed in on the Windows 11 client as Sam with the temporary password. Windows prompted for a new password, which confirms the reset and the "must change" setting both worked.

![Sign-in as user](screenshots/11-user-signin.png)<img width="1074" height="505" alt="IMG_3127" src="https://github.com/user-attachments/assets/1c30436c-632a-46af-adad-0677a9f7e7da" />


### Step 12: User confirmed

Sam replied to confirm they could sign in.

![User confirms](screenshots/12-customer-confirms.png)<img width="1057" height="557" alt="IMG_3128" src="https://github.com/user-attachments/assets/210743c6-a6eb-4ce0-b1ca-641081427244" />


### Step 13: Closed the ticket

I sent a short closing message, then moved the ticket to **Resolved** and **Closed**.

![Ticket closed](screenshots/13-closed.png)<img width="1038" height="479" alt="IMG_3129" src="https://github.com/user-attachments/assets/6427de95-ca46-414f-8db3-9ea8491e824a" />
<img width="1055" height="479" alt="IMG_3130" src="https://github.com/user-attachments/assets/4175c084-0a60-4888-8611-d365e74685dd" />

<img width="1266" height="585" alt="IMG_3132" src="https://github.com/user-attachments/assets/6866c866-8199-4b46-a238-fb24fbb213ac" />
<img width="1052" height="477" alt="IMG_3131" src="https://github.com/user-attachments/assets/d636e026-d624-4f01-af51-6a877ec48e6a" />

---

## Security Practices

- **Verified identity** before any password reset.
- **No passwords in tickets:** temporary passwords were given by phone, never typed into comments.
- **Forced a password change** at next logon, so the desk never knows the user's real password.
- **Internal notes for technical detail**, plain-English replies for the user.
- **Full audit trail** in Jira: who did what, and when.

## What I Learned

- Identity verification is the most important step in a password reset, not the reset itself.
- Using **Pending** correctly keeps SLA reporting accurate.
- Don't close a ticket on your own word. **Wait for the user to confirm** the fix works.
- Good notes mean anyone on the desk can pick up the ticket without asking me what happened.
