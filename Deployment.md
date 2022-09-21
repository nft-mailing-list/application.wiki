Within the `README.md` of the application, we have included 1-click buttons to deploy software to Heroku. Follow the instructions on this page if you want to deploy the database separately and have the frontend hosted elsewhere.

## Database

The database is needed to have persistent storage for the application. We can 1-click set this up with Heroku. It will involve you needing a Heroku account.

You can click this button to setup a PostgresSQL server on Heroku (it is free until November 28th, 2022, then it is $9/month/min).

| [![Deploy to Heroku](https://www.herokucdn.com/deploy/button.svg)](https://dashboard.heroku.com/new?template=https%3A%2F%2Fgithub.com%2Fnft-mailing-list%2Finit-database-heroku) 	| $9/month after 2022-11-28 	|
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|---------------------------	|

<img width="697" alt="Screenshot 2022-09-14 at 21 53 51" src="https://user-images.githubusercontent.com/2313704/190260612-e07a2451-dbe1-4f5a-95a3-7bcf7b5fd2be.png">

Once you have pressed "Deploy App", you should see a success message like below

<img width="697" alt="Screenshot 2022-09-14 at 21 51 35" src="https://user-images.githubusercontent.com/2313704/190259928-6a8c67ba-c735-4097-b5c2-ee4d894fb0f0.png">

Now, we want to click "Manage App" Button, and view the `BACKUP_DATABASE_URL`

<img width="998" alt="Screenshot 2022-09-14 at 21 56 43" src="https://user-images.githubusercontent.com/2313704/190260959-bacfc832-6008-43ff-990b-801cc5aa484c.png">

We want to copy the value of this (the string starting with `postgres://`) so that we can connect the frontend to the database for persistent storage.

## Application

This will deploy the frontend of the application so that users can interact with it and prove ownership of an NFT to sign up to your mailing list.

| [![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fnft-mailing-list%2Fapplication&env=NEXTAUTH_SECRET,NEXTAUTH_URL,DB_URL,RPC_NODE,NEXT_PUBLIC_ENABLE_TESTNETS,NEXT_PUBLIC_SITE_TITLE,NEXT_PUBLIC_ALCHEMY_API_KEY,NEXT_PUBLIC_EVM_CHAIN_ID,NEXT_PUBLIC_EVM_NFT_CONTRACT_ADDRESS,NEXT_PUBLIC_ADMIN_ADDRESS,MAILGUN_PRIVATE_API_KEY,MAILGUN_API_DOMAIN,MAILGUN_FROM_EMAIL&build-command=npm%20run%20vercel-build) 	| ~$0/month 	|
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|-----------	|

Vercel will prompt you to fork this project under your own namespace, you can enter whatever you want in this first input box, but keep it meaningful.

![Screenshot 2022-09-20 at 23 43 35](https://user-images.githubusercontent.com/2313704/191378068-9092a2a4-cd24-494c-b049-aaeeda4b310f.png)

Now you'll need to enter the environmental variables. For instructions on what/where to get these secret values, check [the table in the `README.md` file](https://github.com/nft-mailing-list/application#application)

![Screenshot 2022-09-20 at 23 46 45](https://user-images.githubusercontent.com/2313704/191378418-5928f9a4-8527-4674-a5f6-d94a90655b36.png)

Once you've set that up and deploy, Vercel will prompt you of a successful deployment and you'll be able to navigate to the app. (ie: https://nft-mailing-list-test-824d.vercel.app/)