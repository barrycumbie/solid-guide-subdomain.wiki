> I nuked 🤯 keys, vm instance & restarted the things from class

## 1️⃣ on `local bash`

> `local bash` ==> your dev box terminal 

- removed all ssh keys. 
- `cd` to dir/ where keys are (mine in a `.ssh/` directory)

```bash
rm -r .ssh # removes entire directory, ⚠️ don't do this if you have other ssh keys you are using`
```
```bash
mkdir .ssh # starting over
```

- Re-Gen keys
```bash
ssh-keygen -t ed25519
```

- @ prompts: 
  - name it what you want (mine is `solid-key`)
  - no passphrase, just hit enter. 

## 2️⃣ on g/cloud ☁️ 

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

## 🧵 back to `local bash`: ssh, init code, & `nginx`

- ssh into your g/cloud ☁️ 
- from your `.ssh/` dir

```bash 
ssh bcumbie@34.56.120.230 # ssh user@<location>
```

  - if that fails, be verbose
```bash
ssh -i solid-key bcsumbie@34.56.120.230
```

- now update your virtual OS 
```bash
sudo apt update
```

- now install all the goodies. 
```bash
sudo apt install nodejs npm git nginx
sudo npm install pm2 -g
```

- from here, initialize your code 
```bash
cd ../
```

- gets you out of the virtual prompt & into the directory, try an `ls`
```bash
cd home/bcumbie # use your username 
```

- clone your repo (safe method, get it init. config'd vs. letting your `workflows/main.yml` do all the lifting) 
```bash 
git clone https://github.com/barrycumbie/solid-guide-subdomain.git # your .git repo path
```

- go to the cloned `root/`
```bash
cd solid-guide-subdomain #your repo name
```

- build that `pkg.json` + `node_modules/`
```bash
npm i express
```

- fire it up!
```bash
node app.mjs
```

- should see your console: ```...listening on port 3000```

...if you've got your app built that way 

```js
//...imports and config statements 
const PORT = process.env.PORT || 3000;

//...endpoints and all
app.listen(PORT, () => {
  console.log(`Example app listening on port ${PORT}`)
})
```

- at this point, allegedly, you should be able to see your app using: http://34.56.120.230:3000 (using your external IP) 
  - note! not `https:`
  - also, this didn't work for me but maybe have to wait a bit for it to save, load, & propagate. 

## still on `ssh` in g/☁️, get `nginx` going

- `nginx` is back in your `root/`: you can `cd..` a few times back up to it.
- `nginx` is located in `etc/nginx/
- however, these commands use the full pathway & aren't dependent on you being in that `dir/` 

- nuke the default config. 
```bash 
sudo rm /etc/nginx/sites-enabled/my-site.conf
```



sudo nginx -t


sudo systemctl reload nginx

sudo systemctl restart nginx




http://34.56.120.230:3000/


sudo systemctl start nginx
sudo systemctl enable nginx

https://github.com/LucasHasting/Friday/wiki/fridayoclock-Infrastructure-%E2%80%90-A-Guide