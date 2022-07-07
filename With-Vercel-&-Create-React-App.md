# Setup Pforte with Vercel Serverless functions

## Create a react app

```shell

npx create-react-app pforte-cra

## Or use yarn
## yarn create react-app pforte-cra
cd pforte-cra

```

## Install vercel

```shell

npm install vercel
## Or use yarn
## yarn add vercel

```

## Install pforte

```shell

npm install @pforte/core @pforte/client @pforte/react @pforte/adapter-mongoose @pforte/provider-github

## Or use yarn
## yarn add @pforte/core @pforte/client @pforte/react @pforte/adapter-mongoose @pforte/provider-github

```

## Server configuration

### Create API route

Add a new file: `api/auth/[pforte].js`

```js

import process from "node:process";

import mongooseAdapter from "@pforte/adapter-mongoose";
import pforte from "@pforte/core";
import githubProvider from "@pforte/provider-github";

import dbConnect from "../../lib/dbConnect";

export default pforte({
	adapter: mongooseAdapter(dbConnect),
	providers: [
		githubProvider({
			clientId: process.env.GITHUB_ID,
			clientSecret: process.env.GITHUB_SECRET,
		}),
	],
	maxAge: 24 * 60 * 60, // 1 day
});

```

### Add a database connector

Add a new file: `lib/dbConnect.js`

```js

/**
 * Copied from here: https://github.com/vercel/next.js/blob/canary/examples/with-mongodb-mongoose/lib/dbConnect.js
 */
import mongoose from "mongoose";

const MONGODB_URI = process.env.MONGODB_URI;

if (!MONGODB_URI) {
	throw new Error("Please define the MONGODB_URI environment variable inside .env.local");
}

/**
 * Global is used here to maintain a cached connection across hot reloads
 * in development. This prevents connections growing exponentially
 * during API Route usage.
 */
let cached = global.mongoose;

if (!cached) {
	cached = global.mongoose = { conn: null, promise: null };
}

async function dbConnect() {
	if (cached.conn) {
		return cached.conn;
	}

	if (!cached.promise) {
		const opts = {
			bufferCommands: false,
		};

		cached.promise = mongoose.connect(MONGODB_URI, opts).then(mongoose => {
			return mongoose;
		});
	}
	cached.conn = await cached.promise;
	return cached.conn;
}

export default dbConnect;

```

### Create a new GitHub app

Please create a GitHub App: https://github.com/settings/apps/new

Example for local development:

- Homepage URL: http://localhost:3000
- Callback URL: http://localhost:3000/api/auth/github

![Screen Shot 2022-07-07 at 22 27 13](https://user-images.githubusercontent.com/1148334/177865604-e72325dc-5916-4784-aaf7-079576a15590.png)

Decide who can acces the app:

![Screen Shot 2022-07-07 at 22 29 08](https://user-images.githubusercontent.com/1148334/177865861-2d39b1a2-ab22-46a2-b71b-ca823c056b65.png)

### Create a database

Please setup a database in Mongodb Atlas: https://www.mongodb.com/atlas

If you already have a database you can use on of your clusters. (Mongodb Atlas offers one free cluster)

### Add environment variables

Add a new file: `.env` and add your secrets and keys.

```env

GITHUB_ID=Iv1.xxxxxxxxxxxxx
GITHUB_SECRET=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
MONGODB_URI=mongodb+srv://xxxxx:xxxxx@xxxxx.xxxxx.mongodb.net/xxxxx?retryWrites=true&w=majority
PFORTE_SECRET=some-secret-phrase

```

## Client configuration

In your App (`src/App.js`) add this code:

```js
import { signIn, signOut } from "@pforte/client";
import { useSession } from "@pforte/react";

export default function App() {
	const session = useSession();
	return (
		<>
			<h1>
				My Auth App
			</h1>
			{session ? (
				<>
					<img src={session.user.image} alt={session.user.name} />
					<p>Welcome {session.user.name}</p>
					<button type="button" onClick={signOut}>Sign Out</button>
				</>
			) : (
				<>
					<p>Sign in to see some magic!</p>
					<button
						type="button"
						onClick={() => {
							void signIn("github");
						}}
					>
						Sign In with GitHub
					</button>
				</>
			)}
		</>
	);
}
```

Et Voilà, you are done. 

Please take a look at [the example app](https://github.com/pixelass/pforte/tree/main/examples/vercel)