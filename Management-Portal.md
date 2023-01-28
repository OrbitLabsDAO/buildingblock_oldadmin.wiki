# Management Portal

# Installation

## Clone

clone BuildingBlock management portal onto your local machine.

git clone  https://github.com/OrbitLabsDAO/buildingblocksreporting.git 

then run  the following 2 commands

`npm install --save-dev @11ty/eleventy`

`npm install `

This will set up the BuildingBlock management portal locally on your machine.

## Wrangler

The next thing you need to do is install Wrangler.  You can find the current documentation for this [here](https://developers.cloudflare.com/workers/wrangler/install-and-update/).

## D1 database

D1 is the Cloudflare database that we are using you can find out more information about it [here](https://developers.cloudflare.com/d1/).

To install the database locally run the following command from the root fold where you cloned the management portal.

`wrangler d1 execute DB --local  --file=./scripts/sql/schema.sql`

## Create environment variables 

We have to rename two files at the root of the project. These files contain the following environment variables.


_.env

_.dev.vars

to 

.env

.dev.vars

Both of these files are the same but for some reason, Cloudflare decided not to use the industry standard .env for their functions so we have to replicate it to get it working locally.  In production, we only have one set of environment variables.

ADMINURL=http://localhost:8789/

APIURL=http://localhost:8789/api/

BEARERTOKEN=

BLOCKCHAINNETWORK=BNB

BLOCKEXPLORER=https://testnet.bscscan.com/

CANCREATEACCOUNT=0

CLOUDFLAREURL=

COMPLEXPASSWORD=0

CROWDFUNDURL=http://localhost:8788/

CRYPTOSALT=fdsfhsjdfhsdufysdufyu8ewyfefwefe

EMAILAPIURL=

FACTORYCONTRACTABI=[{"inputs":[{"internalType":"string","name":"_name","type":"string"},{"internalType":"string","name":"_symbol","type":"string"},{"internalType":"uint256","name":"_amount","type":"uint256"},{"internalType":"bytes32","name":"_salt","type":"bytes32"}],"name":"deploy","outputs":[{"internalType":"address","name":"","type":"address"}],"stateMutability":"payable","type":"function"}]
FACTORYCONTRACTADDRESS=0xbf86927f6ce7946608b3e64c91775e4845bc78dd

FORGOTPASSWORDEMAILTEMPLATEID=

NETWORK=testnet

PAYMENTLINKTEMPLATEID=

PAYMEURL=http://localhost:8790/

PAYMEUSERID=1

PRODUCTNAME=Building Blocks

RPCURL=https://bsc-dataseed.binance.org

SECRET=974this is the stupid secret that no will ever be able to guess344342!

SENDEREMAILNAME=

SIGNUPEMAILTEMPLATEID=

## Run it

run the command

`./build.sh

open a browser and go to the following [URL](http://localhost:8789/) and login in with following details

`test@orbitlabs.xyz`

`test`

You will see 2 properties, these are test properties so you can see the system running. Feel free to delete these if you want.

# Production

Pushing the site to production requires a few more steps the first thing you have to do is push the project to your GitHub account.

## Github

If you do not have a GitHub account sign up for one [here](https://github.com/).

create a new repository using this [guide](https://docs.github.com/en/get-started/quickstart/create-a-repo)

Once you have done this simply add it as a remote

`git remote add <youroriginname> <githuburl>`

`git add .`

`git commit -a -m 'first'`

`git push <youroriginname> master`




## Cloudflare

If you do not yet have a Cloudflare account please sign up by clicking on this [link](https://dash.cloudflare.com/sign-up?lang=en-US).

Once you have signed up click Pages from the menu on the left. 

![](https://imagedelivery.net/9dYZtR12J2uzlEZe4Joa5w/5c590986-f70c-46d5-7540-46cd284f0d00/public)



