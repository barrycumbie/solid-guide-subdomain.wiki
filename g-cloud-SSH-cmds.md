## Nuke 🤯 and restarted some things from class

### on `local bash`

> `local bash` ==> your dev box terminal 

- removed all ssh keys. 
- `cd` to dir/ where keys are (mine in a `.ssh/` directory)

```bash
rm -r .ssh # removes entire directory, ⚠️ don't do this if you have other ssh keys you are using`
```
```bash
mkdir .ssh # starting over
```

Re-Gen keys

```bash
ssh-keygen -t ed25519
```

@ prompts: 
- name it what you want (mine is `solid-key`)
- no passphrase, just hit enter. 

### on g/cloud ☁️ 

- I deleted my instances and started a new one. 
- Named: solid-guide-subdomain-machine
- options I selected
  - `N1`
  - `Shared-core, f1-micro` 
  - Put in SSH public key (copied from `local bash`: `cat solid-key.pub`
  - select: `http` & `https` on firewall
- save it!
- grab the external URL, e.g., http://34.56.120.230/

> [complete g/cloud vm instance config](https://github.com/barrycumbie/solid-guide-subdomain/wiki/G-Cloud-Confi) 

### back to `local bash`

ssh user@<location>
sudo apt update


sudo apt install nodejs npm git nginx
sudo npm install pm2 -g

Cd ../
Cd home/user name

Clone repo…

Cd to repo 

Npm I express 

Node app.mjs

Listeninng on 3k? 

sudo rm /etc/nginx/sites-enabled/my-site.conf
sudo nginx -t

sudo systemctl reload nginx

sudo systemctl restart nginx




http://34.56.120.230:3000/


sudo systemctl start nginx
sudo systemctl enable nginx

https://github.com/LucasHasting/Friday/wiki/fridayoclock-Infrastructure-%E2%80%90-A-Guide