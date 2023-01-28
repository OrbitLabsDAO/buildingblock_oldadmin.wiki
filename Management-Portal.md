# Management Portal

# Installation

## Clone

clone BuildingBlock management portal onto your local machine.

git clone  https://github.com/OrbitLabsDAO/buildingblocksreporting.git 

then run  the following 2 commands

`npm install --save-dev @11ty/eleventy`

`npm install `

This will set up the BuildingBlock management portal local on your machine.

## Wrangler

The next thing you need to do is install Wrangler.  You can find the current documentation for this [here](https://developers.cloudflare.com/workers/wrangler/install-and-update/).

# D1 database

D1 is the Cloudflare database that we are using you can find out more information about it [here](https://developers.cloudflare.com/d1/).

To install the database locally run the following command from the root fold where you cloned the management portal.

`wrangler d1 execute DB --local  --file=./scripts/sql/schema.sql`



## Cloudflare

If you do not yet have a Cloudflare account please sign up by clicking on this [link](https://dash.cloudflare.com/sign-up?lang=en-US).

Once you have signed up click Pages from the menu on the left. 

![](https://imagedelivery.net/9dYZtR12J2uzlEZe4Joa5w/5c590986-f70c-46d5-7540-46cd284f0d00/public)



