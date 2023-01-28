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

## D1 database

D1 is the Cloudflare database that we are using you can find out more information about it [here](https://developers.cloudflare.com/d1/).

To install the database locally run the following command from the root fold where you cloned the management portal.

`wrangler d1 execute DB --local  --file=./scripts/sql/schema.sql`

## Create environment variables 

We have to rename two files at the root of the project

_.env
_.dev.vars

to 

.env
.dev.vars

Both of these files are the same but for some reason, Cloudflare decided not to use the industry standard .env for their functions so we have to replicate it to get it working locally.  In production, we only have one set of environment variables.

API = The API is set to the local host but you should change it to your domain route in most cases

SECRET = Change the secret to something else, this is the Key that JWT uses. 

CANCREATEACCOUNT = 1 on 2 off.  This allows you to disable the create account

CLOUDFLAREURL=https://api.cloudflare.com/client/v4/accounts/8851e575353a23f4511fbe2d1a74505e/images/v2/direct_upload

BEARERTOKEN=PbgI1GP3zctBx7U6rV1xlWzdJvzvg64X6EPuZBd9

EMAILAPIURL=http://127.0.0.1:8787

PRODUCTNAME=Building Blocks

ADMINURL=http://localhost:8789/

SENDEREMAILNAME=cryptoskillz

SIGNUPEMAILTEMPLATEID=30429839

FORGOTPASSWORDEMAILTEMPLATEID=30458239

ADMINURL=http://localhost:8789/

SECRET=974this is the stupid secret that no one will ever be able to guess344342!

CANCREATEACCOUNT=0

APIURL=http://localhost:8789/api/

COMPLEXPASSWORD=0

RPCURL=https://bsc-dataseed.binance.org

FACTORYCONTRACTADDRESS=0xbf86927f6ce7946608b3e64c91775e4845bc78dd

FACTORYCONTRACTABI=[{"inputs":[{"internalType":"string","name":"_name","type":"string"},{"internalType":"string","name":"_symbol","type":"string"},{"internalType":"uint256","name":"_amount","type":"uint256"},{"internalType":"bytes32","name":"_salt","type":"bytes32"}],"name":"deploy","outputs":[{"internalType":"address","name":"","type":"address"}],"stateMutability":"payable","type":"function"}]

BLOCKCHAINNETWORK=BNB

CRYPTOSALT=fdsfhsjdfhsdufysdufyu8ewyfefwefe

BLOCKEXPLORER=https://testnet.bscscan.com/

NETWORK=testnet

CROWDFUNDURL=http://localhost:8788/

EMAILAPIURL=https://email.cryptoskillz.workers.dev

PRODUCTNAME=Building Blocks

SIGNUPEMAILTEMPLATEID=30429839

SENDEREMAILNAME=cryptoskillz

SIGNUPEMAILTEMPLATEID=30429839

FORGOTPASSWORDEMAILTEMPLATEID=30458239




These files contain the following environment variables.








## Cloudflare

If you do not yet have a Cloudflare account please sign up by clicking on this [link](https://dash.cloudflare.com/sign-up?lang=en-US).

Once you have signed up click Pages from the menu on the left. 

![](https://imagedelivery.net/9dYZtR12J2uzlEZe4Joa5w/5c590986-f70c-46d5-7540-46cd284f0d00/public)



