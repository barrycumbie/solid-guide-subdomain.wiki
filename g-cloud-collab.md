## Add users via Google Cloud IAM + OS Login (recommended)

This is the cleanest method because access is tied to Google accounts and centrally managed.

## IAM Steps
1. Go to Google Cloud Console → IAM & Admin → IAM
1. Click Grant Access
1. Add the collaborator’s Google email
  - Give role: `Compute OS Login` (or `Compute OS Admin Login` for sudo)

## ⭐ often overlooked! Enable OS Login on your VM:

- VM Instance → Edit → **Enable OS Login**
- open `vm instance`, click `edit` ✏️ 
- search for `meta`
- add a new thingy under it: `enable-oslogin` and value to `TRUE`

##  User then connects via SSH in console

- how 'bout an issue card...paste it in a cnvs msg to Cumbie with url if you invited him (me)


***

<img width="1154" height="702" alt="Screenshot 2025-11-19 at 15 19 16" src="https://github.com/user-attachments/assets/204c8cc4-f5f0-4f37-bb8d-a0a2e5cfea76" />
