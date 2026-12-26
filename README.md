# NERP Template App

This template provides a basic fullstack website that can be used a starting point for any website.

Here's the tech stack:

- Node.js
- Express
- React (Vite)
- Postgres
- Prisma ORM
- Vercel (and Neon for a database)

## Creating New Projet

Click the `Use this template` button on github and creatae a new repo. then in your terminal clone the new repository

```
git clone git@github:<username>/<repo_name>.git
cd <repo_name>
```

## Project Setup

run install script in root folder

```
npm install
```

navigate the server folder and make an .env file

```
cd server
touch .env
```

the .env file needs a `DATABASE_URL` and a `VITE_API_URL` variable.

```
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/<DATABASE_NAME>"
VITE_API_URL="http://localhost:<PORT>"
```

While inside of the server folder when can run `npm install`

- This will run two postinstall scripts `prisma:generate` and `prisma:migrate` which will setup your database with an example table.
- When ever you make changes to your database you will have two run these two scripts again.
- Here you can also run the seed file

```
npm install
npm run seed
```

navigate back to the root folder and run the dev script to run the frontend and the backend concurrently

```
cd ../
npm run dev
```

## Hosting

For hosting this project is setup to use [Vercel](https://vercel.com/home) along with [Neon](https://vercel.com/marketplace/neon) to have a website with a personal database. To setup hosting a server and a frontend for our website we will need two vercel deployments and have our frontend query our backend.

We start by hosting the server. Create a new project on vercel and connect it to the projects github repo:

- Root Directory: `server`
- Application Preset: `Other`
- Project Name: `<Project_Name>-server`
- Install Command: `npm install`
<p align="center">
  <img src="public/assets/server-prop.png" alt="New 
  Server" width="600">
</p>

Make sure to make a Neon account and copy the connection string, then make an enviroment variable

- Key: `DATABASE_URL`
- Value: `postgresql://postgres:postgres@localhost:5432/<DATABASE_NAME>`
- If you have a different postgres database that you use you can put in the connection string instead.
<p align="center">
  <img src="public/assets/server-vars.png" alt="Server env variables" width="600">
</p>

You should be able to host the website and get a greeting if you go to `/hello`

Next we need to do the samething for the frontend

- Root Directory: `./`
- Application Preset: `Vite`
- Project Name: `<Project_Name>`
- Build Command: `vite build`
- Install Command: `npm install`
<p align="center">
  <img src="public/assets/client-prop.png" alt="New 
  Client" width="600">
</p>

Here we need an enviroment variable that is the base url of your previously hosted server

- Key: `VITE_API_URL`
- Value: `<SERVER_BASE_URL>`
<p align="center">
  <img src="public/assets/client-vars.png" alt="Client env variables" width="600">
</p>

Now you should be able to host the frontend and see it connected to the backend.

## Things of Note

### Server Protection

Since anything can query your hosted server remember to protect all you routes with middleware

### Postinstall scripts

When running the install script the server folder remember to have the .env file setup so that the postinstall scripts can run without error

### Prisma ORM

When updating the tables of the database inside of `server/prisma/schema.prisma` you have to update the database manually with `prisma:generate` and `prisma:migrate`

### Querying Database

In the frontend we will have to use our `VITE_API_URL` enviroment variable to know what url we should use. on the frontend we use `const API_URL = import.meta.env.VITE_API_URL` then you will use this url inside of a fetch call:

```
fetch(`${API_URL}/api/greetings/6`)
      .then((res) => res.json())
      .then((data) => setGreeting(data.message));
```
