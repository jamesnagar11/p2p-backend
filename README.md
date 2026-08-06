## Signaling Server for my p2p video calling app

## Steps to Setup locally
- Install node
- Get yourself a postgres db
  - Get it either from neondb
  - get it locally using docker
  - `docker run -d -p 5432:5432 --name postgres -e POSTGRES_PASSWORD=secretpassword postgres`
  - your url for local postgres instant will look like this => `postgresql://postgres:mypassword@localhost:5432/mydb`

- Copy Paste the Postgres URL in .env
- commands to run afterwards
`npm install`
`npx prisma migrate deploy`
`npx prisma generate`
`npm run dev`
