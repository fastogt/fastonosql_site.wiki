Building FastoNoSQL site
==================

Clone sources:
-------------
`git clone git@github.com:fastogt/fastonosql_site.git`<br>
`cd fastonosql_site`<br>
`git submodule update --init --recursive`<br>

Install needed services:
-------------
`apt-get install npm mongodb-server rabbitmq-server`<br>

Create config files:
-------------
`nano config/database.js`<br>
`nano config/settings.js`<br>

Start service:
-------------
`nodejs server.js`<br>