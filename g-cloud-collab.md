## Add users via Google Cloud IAM + OS Login (recommended)

This is the cleanest method because access is tied to Google accounts and centrally managed.

### Steps
1. Go to Google Cloud Console → IAM & Admin → IAM
1. Click Grant Access
1. Add the collaborator’s Google email
  - Give role: `Compute OS Login` (or `Compute OS Admin Login` for sudo)
1. Enable OS Login on your VM:
  - VM Instance → Edit → **Enable OS Login**
1. User then connects via SSH in console