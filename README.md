# genmusic-front

Web client for GenMusic: describe how you feel and get a Spotify playlist that
matches it. The API lives in
[genmusic-back](https://github.com/vitucordeiro/genmusic-back).

## Features

- **Mood to playlist.** The user writes a mood or emotion and the back end asks
  an LLM to build a matching playlist.
- **Spotify integration.** Connects to the user's Spotify account to create and
  fill the playlist.
- **Accounts.** Sign-in with Clerk. A Clerk webhook (`user.created`) syncs new
  users into MongoDB, so the app keeps its own user record.

## Stack

Next.js, TypeScript, Clerk, Prisma, MongoDB.

## Running locally

Prerequisites: Node.js, a MongoDB database and a Clerk application.

```bash
git clone https://github.com/vitucordeiro/genmusic-front
cd genmusic-front
npm install
cp .env.example .env   # fill DATABASE_URL and the Clerk keys
npx prisma generate
npm run dev
```

### Clerk webhook in development

Clerk needs a public URL to deliver webhooks. Expose the dev server with ngrok:

```bash
ngrok http --domain=<your-ngrok-domain> localhost:<PORT>
```

Then add a webhook for `user.created` in the Clerk dashboard pointing to that
URL.
