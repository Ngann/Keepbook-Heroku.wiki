#### Switching endpoint for the database:

The connection to the database is located in two places:

To update the endpoint to an existing database, make sure endpoint matches in both places.
```
server/prisma/prisma.yml
src/generated/prisma-client/index.js
```

To create a new database, clear out the endpoints, run prisma deploy and the terminal will walk you through as series of questions to create the new database.
```
prisma deploy
````


Should look something like this:
```
ngans-mbp:server ngan$ prisma deploy
? Set up a new Prisma server or deploy to an existing server? Use existing datab
ase
? What kind of database do you want to deploy to? MySQL
? Does your database contain existing data? Yes
? Enter database host localhost
? Enter database port 4000
? Enter database user 
? Enter database password [hidden]
 ▸    'ECONNREFUSED': connect ECONNREFUSED 127.0.0.1:4000

Get in touch if you need help: https://spectrum.chat/prisma
To get more detailed output, run $ export DEBUG="*"
ngans-mbp:server ngan$ prisma deploy
? Set up a new Prisma server or deploy to an existing server? Demo server + MySQ
L database
Opening https://app.prisma.io/cli-auth?secret=$2a$08$Uxiwk1QoMbgx4rhvmAL/B. in the browser

Authenticating ✔
Authenticated with ngann.dev@gmail.com
? Choose the region of your demo server ngan-nguyen-13344c/demo-us1
? Choose a name for your service vendor
? Choose a name for your stage dev

Written endpoint `https://us1.prisma.sh/ngan-nguyen-13344c/vendor/dev` to prisma.yml

Creating stage dev for service vendor ✔
Deploying service `vendor` to stage `dev` to server `prisma-us1` 1.0s
```


