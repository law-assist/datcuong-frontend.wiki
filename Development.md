## Locally
1. Setup environment variables. Create an `.env` file in the root directory with these lines
```
NEXT_PUBLIC_API_HOST=http://localhost:5000

REMOTE_PROTOCOL=https
REMOTE_HOSTNAME=storage.googleapis.com
REMOTE_PHOTO_MOCK_DATA=picsum.photos

NEXTAUTH_SECRET=TIOIOZ9iFZBt3MEQu6T9An3pJfBN//M8iqFY6NcvJlZnv/RHs8D9nMrrRT/Ynnb3O2MLKLCHUgSbok+4DbWYPw
NEXTAUTH_URL=http://localhost:3000/


NODE_TLS_REJECT_UNAUTHORIZED=0
```

2. Checkout to `dev` branch (in case you are not in current local branch)
```
git checkout dev
```

3. Install dependencies
```
npm install --legacy-peer-deps
```

4. Run the program
```
npm run dev
```
5. Start your development!

## Dev container
Recommended using [Visual Studio Code](https://code.visualstudio.com/) for development in container. Check this [document](https://code.visualstudio.com/docs/devcontainers/containers) for setting up a dev container.

Follow the first 2 step as above

3. From VS Code command palette, type "Reopen" and choose "Dev Containers: Reopen in Containers" option

  ![Dev Container option](https://github.com/law-assist/DACN-242/wiki/image/reopen-in-container-option.png)

4. Now, you can start developing normally after dev container finish building like on your local machine