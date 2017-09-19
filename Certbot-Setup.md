# Setting up SSL with certbot

## Nginx Server

We will need an nginx server to host some static files required to get our certificates

First, make sure you have an nginx server set up and running:
[Getting Started](https://www.nginx.com/blog/setting-up-nginx/)

Navigate to:
```/etc/nginx/sites-available```

Edit your default config:
```sudo nano default```

Make sure that you have these lines in your config
```
listen 80 default_server;
listen [::]:80 default_server;
```

Make sure that these lines in your config are commented out (#)
```
#listen 443 ssl default_server;
#listen [::]:443 ssl default_server;
```

Set your server name:
```server_name test.example.com;```

Save and close your config file

## Getting your certificates

Install certbot
```
sudo apt-get update
sudo apt-get install software-properties-common
sudo add-apt-repository ppa:certbot/certbot
sudo apt-get update
sudo apt-get install certbot
```

Getting your certbot certificates
```sudo certbot certonly```

Follow the instructions that it presents to you
For the first option, make sure you select option 2 (use existing webroot)
For your webroot, enter the following: 
```/var/www/html```

## Setting up your Sails or Express app to use SSL

Your certificates should be located at: 
```/etc/letsencrypt/live/```

You are mainly interested in your cert file (cert.pem) and your private key (privkey.pem)

You will need to set up your app to listen on port 443 (or redirect 443 to that port)

**For express:**

```
//app.js
const options = {
    cert: fs.readFileSync('/etc/letsencrypt/live/fullchain.pem'),
    key: fs.readFileSync('/etc/letsencrypt/live/privkey.pem')
};
https.createServer(options, app).listen(443);
```

**For sails:**

```
//config/env/production.js
ssl: {
  key: require('fs').readFileSync('/etc/letsencrypt/live/as.api.pear-cap.com/privkey.pem'),
  cert: require('fs').readFileSync('/etc/letsencrypt/live/as.api.pear-cap.com/cert.pem')
},

port: 443,
```

## Setting up your cronjob

First you need to make sure everything works using a dry-run test:

```sudo certbot renew --dry-run```

If this returns a succcess, proceed to the next step.

Open crontab to add a new cronjob which is running once a week to check the status of our certificates:

```sudo crontab -e```

Select your editor and paste the following into your crontab

```
30 2 * * 1 certbot renew >> /var/log/certbot-auto-renew.log  
35 2 * * 1 service nginx reload
```

This cronjob will run every Monday at 2:30 am, and reload Nginx at 5 minutes later (without reloading the new certificates would be ignored). All output of the auto-renewal process will be stored in /var/log/certbot-auto-renew.log.