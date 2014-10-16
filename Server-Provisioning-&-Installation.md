# Server Provisioning & Installation

## Preamble

Postcodes.io is a lightweight API server to query the UK's [free Postcode Directory](http://www.ons.gov.uk/ons/guide-method/geography/products/postcode-directories/-nspp-/index.html) for postcode and location data over HTTP. We're quite happy about how many developers it has helped and are very grateful for all the feedback received. We're also quite happy about how it's performed. Postcodes.io currently serves over a million requests every month and has a pretty good uptime record (99.99% at time of writing).

There are scenarios where postcodes.io falls short. Among some of the limitations are: 
- Current limits are too low for expensive queries (such as bulk or range queries)
- You want to avoid the latency of requesting data over the web
- You want firm guarantees about the availability of postcodes.io

Fortunately hosting a clone or fork of postcodes.io is very simple and very cheap on a virtual machine. This wiki page will provide end-to-end instructions on hosting your own copy on a new virtual machine using Ubuntu 14.04. If you've already procured a clean VPS, these instructions should take 15-30minutes to finish.

## Installation Steps

- [Server Provisioning](#provisioning)
- [Install git](#git)
- [Install node.js](#nodejs)
- [Install Postgres/Postgis](#postgres)
- [Cloning and configuring a local copy of Postcodes.io](#cloning)
- [Provisioning your database and downloading postcode data](#database)
- [Exposing your server over a network or the web](#expose)

### <a name="provisioning"></a>Server Provisioning

For the purposes of this write up we'll be installing Postcodes.io on an Ubuntu (14.04) VPS over SSH. The VPS requirements are quite low - a single core, 512MB machine would suffice.

If you're looking for reliable machines based in London, [Linode.com](www.linode.com) and [DigitalOcean.com](www.digitalocean.com) are quite good.

Before you start installing postcodes.io, please take a few minutes to secure your VPS and to create a new (non-root) user with sudo privileges. Linode have an excellent guide [here](https://www.linode.com/docs/security/securing-your-server).

### <a name="git"></a>Install git

Git is a version control system. You'll need Git installed to clone postcodes.io

`sudo apt-get update`

`sudo apt-get install git-core`

### <a name="nodejs"></a>Install node.js

Postcodes.io is written in javascript and requires Node.js to run.  It's extremely performant if you're just interested in creating JSON HTTP services like postcodes.io.

`sudo apt-get update`

`sudo apt-get install python-software-properties python g++ make`

`sudo add-apt-repository ppa:chris-lea/node.js`

`sudo apt-get update`

`sudo apt-get install nodejs`

### <a name="postgres"></a>Install Postgresql & Postgis

Postgresql is a popular open-source RDBMS. We need the Postgis extension to allow for geolocation queries.

`sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt trusty-pgdg main" >> /etc/apt/sources.list'`

`wget --quiet -O - http://apt.postgresql.org/pub/repos/apt/ACCC4CF8.asc | sudo apt-key add -`

`sudo apt-get update`

`sudo apt-get install postgresql-9.3-postgis-2.1 pgadmin3 postgresql-contrib`

The initial setup for postcodes.io requires a Postgresql user with "superuser" privileges. The following instructions will allow you to create a new superuser as postgres. Please fill in <your_username> with your  username.

`sudo su postgres`

`createuser <your_username> -s`
`exit`

### <a name="cloning"></a>Cloning and configuring a local copy of Postcodes.io

With Git installed, you can download a clone of postcodes.io into your home directory and install dependencies.

`cd ~`

`git clone https://github.com/ideal-postcodes/postcodes.io.git`

`cd postcodes.io/ && npm install`

### <a name="database"></a>Provisioning your database and downloading postcode data

Postcodes.io is packaged with a script which will provision postgres with the necessary user, database and extensions. It will then download a hosted copy of our database and pipe it straight into Postgresql.

`npm run setup`

At the start of the setup process, you will be prompted to enter your Postgres user created earlier (i.e. <your_username>).

If your user credentials are accepted, the script will proceed to download and load the database. This could take up to 5 minutes.

### <a name="run"></a>Run the App

The following command will run the app on Port 8000 (by default)

`node server.js`

You can run a quick test to see it working using curl

`curl localhost:8000/postcodes/NR305NR`

When running in production, we strongly advise using a process manager. A process manager will easily allow you to run the server as a background process and will automatically restart the server if it dies. We like [pm2]. To install and run postcodes.io with pm2, follow these instructions.

`sudo npm install pm2 -g --unsafe-perm`

`pm2 start server.js`

You can check on the server with `pm2 list`

You can restart the server with `pm2 restart all`

### <a name="expose"></a>Exposing your server over a network or the web

If you'll be running postcodes.io in a trusted network