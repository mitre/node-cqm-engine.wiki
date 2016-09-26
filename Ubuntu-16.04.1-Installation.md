# Install instructions for Ubuntu 16.04.1

These instructions will show you how to install the eCQM calculation services on Ubuntu.

## Install MongoDB

Follow the instructions at [Digital Ocean](https://www.digitalocean.com/community/tutorials/how-to-install-mongodb-on-ubuntu-16-04).

## Install redis

    sudo apt-get install redis-server

## Install node.js

    sudo apt-get install nodejs
    sudo apt-get install npm

## Clone the code and pull its dependencies

    git clone https://github.com/mitre/node-cqm-engine.git
    cd node-cqm-engine
    npm install

## Load the measure bundle

    nodejs load_bundle.js -b PATH_TO_BUNDLE/bundle.zip

Where PATH_TO_BUNDLE is the path to the measure bundle.

TODO: Need to publish modified measure bundle.

## Run the back end

    nodejs qr_monitor.js
    nodejs calculation_job.js 