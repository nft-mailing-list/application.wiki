Within the `README.md` of the application, we have included 1-click buttons to deploy software to the cloud; Heroku and Vercel.

## Database

The database is needed to have persistent storage for the application. We can 1-click set this up with Heroku. It will involve you needing a Heroku account.

You can click this button to setup a PostgresSQL server on Heroku (it is free until November 28th, 2022, then it is $9/month/min).

[![Deploy to Heroku](https://www.herokucdn.com/deploy/button.svg)](https://dashboard.heroku.com/new?template=https%3A%2F%2Fgithub.com%2Fnft-mailing-list%2Finit-database-heroku) ($9/month after 2022-11-28)

<img width="697" alt="Screenshot 2022-09-14 at 21 53 51" src="https://user-images.githubusercontent.com/2313704/190260612-e07a2451-dbe1-4f5a-95a3-7bcf7b5fd2be.png">

Once you have pressed "Deploy App", you should see a success message like below

<img width="697" alt="Screenshot 2022-09-14 at 21 51 35" src="https://user-images.githubusercontent.com/2313704/190259928-6a8c67ba-c735-4097-b5c2-ee4d894fb0f0.png">

Now, we want to click "Manage App" Button, and view the `BACKUP_DATABASE_URL`

<img width="998" alt="Screenshot 2022-09-14 at 21 56 43" src="https://user-images.githubusercontent.com/2313704/190260959-bacfc832-6008-43ff-990b-801cc5aa484c.png">

We want to copy the value of this (the string starting with `postgres://`
