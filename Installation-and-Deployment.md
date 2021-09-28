These instructions guide you through setting up HistoryForge to run on a single server for your community.

# Prerequisites
## Your computer
A Mac, Linux, or Windows computer running Git. For Windows, use the Git Bash Client. You'll need to be able to clone this repository and push it onto a cloud server.
## A hosting server
We use DigitalOcean but the choice is entirely yours. The instructions are specific to DigitalOcean but are readily adaptable to AWS if you know what you are doing.

# Fire up the Server
From your DigitalOcean dashboard, create a new droplet with the following settings:
    - Distribution: Ubuntu 20.04 (LTS)
    - Plan: Basic $10/mo to start. You can upgrade later as needed.
    - Choose a data center near you. We use New York 1.
    - Select additional options: Monitoring
    - Authentication - by SSH Key NOT password - follow the instructions if you don't have an SSH key and/or don't know what that means!
    - Finalize and create 1 droplet - give it a meaningful name such as "historyforge"
    - Enable Backups
    - Copy the IP address of the droplet created

# Get the Code
While droplet is building, download the code from GitHub to your computer: 
```
git clone git@github.com:historyforge/historyforge.git`
```

Connect the code to the droplet you just created:  (hf is short for historyforge, to save typing)
```
git remote add dokku dokku@DROPLET.IP.NUMBER.HERE:hf
```

You won't be running the code on your computer unless you want to. It is just a current necessary step because of the way Dokku works.

# Prepare the Server
Log into your new droplet using SSH in the terminal (Terminal app or Git Bash Client).
```
ssh root@YOUR.SERVER.IP.ADDRESS
```

Logged in? First update the system. It will ask you a few questions - say yes - and churn for awhile.
```
apt update -qq && apt upgrade -y && apt autoremove -y
```

While the updates install, it is a good time to go to your DNS provider and set up the domain you will use for your historyforge installation. You need to create an "A" record pointing at the IP address. So I might create an A record for `historyforge.thehistorycenter.net` to point to `157.230.234.235`.

Now install dokku. Go here to get the most current [installation instructions](https://dokku.com/docs/getting-started/installation/), which will look something like the following but with the current version number:
```
wget https://raw.githubusercontent.com/dokku/dokku/v0.21.4/bootstrap.sh;
sudo DOKKU_TAG=v0.21.4 bash bootstrap.sh
```

It will churn and gurgle for a few minutes as it installs Docker, herokuish, nginx, dokku, and other packages. While it churns open a web browser and enter the IP address of your droplet in the address bar. When the install is complete, keep refreshing until you see a page that says "Dokku Setup". It should have a big text box with your SSH key in it. Click "complete setup". Failure to do this will leave your system vulnerable to hacking.

After you have done that final confirmation step, reboot your droplet:
```
reboot
```

# Set Up the Server
```
# Log into the server:
ssh root@YOUR.SERVER.IP.ADDRESS

# Install the necessary dokku plugins:
dokku plugin:install https://github.com/dokku/dokku-postgres.git postgres
dokku plugin:install https://github.com/dokku/dokku-letsencrypt.git

# Create the app on Dokku:
dokku apps:create hf

# Create the persistent file storage location (aka where to put image and document files you upload)
cd /var/lib/dokku/data/storage
mkdir storage
chown -R 32767:32767 storage
cd
dokku storage:mount hf /var/lib/dokku/data/storage/storage:/app/storage

# Create the database:
dokku postgres:create hf
dokku postgres:link hf hf

# Get your app ready to talk to the web:
dokku domains:add hf yourdomain.com www.yourdomain.com
dokku config:set hf PROXY_BUFFERS="8 512k" PROXY_BUFFER_SIZE="512k" PROXY_BUSY_BUFFERS_SIZE="512k"
```

# Configure HistoryForge
Here is the most tedious part of the whole enterprise. On your local computer, open up the file ".exampleconfig" in the root of the project folder.

### Secret keys
For SECRET_KEY_BASE and DEVISE_SECRET_KEY, go to [a password generator](https://passwordsgenerator.net) and create strong passwords with no symbols with length of 23. These are used to encrypt session cookies and passwords.

### Email sending
HistoryForge sends email to invite new users, to reset passwords, and for contact forms. So you'll need an email sending account. We use [SendGrid](https://sendgrid.com). Set up a free account, create an API key, and paste it in the SMTP_PASSWORD spot.

Once you've filled in all the blanks, log into your HF server. Copy the whole file and paste it into your SSH terminal where earlier you pasted those `dokku` commands. Press <Enter>. It should churn a bit and then tell you that the `App hf has not been deployed.`

# Shebang
Time to bring your HistoryForge to life. Push the code from your local machine to the droplet. From a terminal on your local computer, in your HistoryForge project folder, type:
```
git push dokku master
```
It should churn and gurgle for a long time with messages about fetching buildpacks, installing, detecting, writing, etc. Once it's done, you should be able to open it in a web browser.

# Security
Time to add SSL to your HistoryForge. That's what puts the S on HTTPS. SSH back into the droplet and type:
```
dokku letsencrypt hf
```

# Initialize HistoryForge
SSH into the server (if you're not already there from the previous step) and type:
```
dokku enter hf web
```
You should soon see a prompt that starts with `herokuishuser`. Then type:
```
bundle exec rails init
```

It should churn and gurgle for a bit as it loads data. Then it will ask you for a user name and email to generate a super user account. Its final act will be to give you the password. Finally, `exit` to get out of the dokku shell. You now have a running HistoryForge!

## Settings
Visit the URL for your HF installation. Log in with the admin email and password that you just created. You should see an Admin menu on the top bar. Click on it and then on Settings. This is where you control which censuses are active, and where you need to enter additional configuration variables to make HistoryForge work.

### Google Maps
Google Maps are at the heart of HistoryForge. You'll need to get an API key to use Google Maps. As this is a common procedure in the world, Google has [instructions](https://developers.google.com/maps/documentation/javascript/get-api-key).
Set up Google API Console with billing. You'll need to add the Maps Javascript API and the Geocoding API. Paste the keys into the relevant spots. There is room for two so that you can limit the public maps key to your domain and limit the geocoding key to server access only. 

### ReCaptcha
Unless you want your contact form to pelt you with all kinds of spam, you'll need to set up a free ReCaptcha account. Go to [google.com/recaptcha](https://google.com/recaptcha) and create a V2 Checkbox. Enter the keys into the example config.

### Default Map Center
Go to Google Maps and find the center of the locality that is the heart of your HistoryForge. Once you've found it, the URL should be something like https://www.google.com/maps/@42.4449141,-76.4981328,15z. The latitude is the number after the "/@". The longitude is the second number, between the commas. The last number, ending in "z", is the zoom level, which isn't needed here.

### Sponsor
Finally you'll need to tell HistoryForge where to send contact emails and who is sending them. Also the name and URL of the sponsoring organization.
