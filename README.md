# derby-attendance

This template should help get you started developing with Vue 3 in Vite.

## Recommended IDE Setup

[VS Code](https://code.visualstudio.com/) + [Vue (Official)](https://marketplace.visualstudio.com/items?itemName=Vue.volar) (and disable Vetur).

## Recommended Browser Setup

- Chromium-based browsers (Chrome, Edge, Brave, etc.):
  - [Vue.js devtools](https://chromewebstore.google.com/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd)
  - [Turn on Custom Object Formatter in Chrome DevTools](http://bit.ly/object-formatters)
- Firefox:
  - [Vue.js devtools](https://addons.mozilla.org/en-US/firefox/addon/vue-js-devtools/)
  - [Turn on Custom Object Formatter in Firefox DevTools](https://fxdx.dev/firefox-devtools-custom-object-formatters/)

## Type Support for `.vue` Imports in TS

TypeScript cannot handle type information for `.vue` imports by default, so we replace the `tsc` CLI with `vue-tsc` for type checking. In editors, we need [Volar](https://marketplace.visualstudio.com/items?itemName=Vue.volar) to make the TypeScript language service aware of `.vue` types.

## Customize configuration

See [Vite Configuration Reference](https://vite.dev/config/).

## Project Setup

```sh
npm install
```

### Compile and Hot-Reload for Development

```sh
npm run dev
```

### Type-Check, Compile and Minify for Production

```sh
npm run build
```

## Cloud Synchronization

SLOTH supports bi-directional synchronization with CouchDB-compatible databases.

### Syncing with IBM Cloudant

1. **Create a Cloudant Instance**: Log in to your IBM Cloud account and create a Cloudant database.
2. **Create a Database**: In the Cloudant dashboard, create a new database (e.g., `derby_attendance`).
3. **Configure IAM API Key**: 
   - Go to **Service credentials** and create a new credential.
   - Note the `apikey` and `url`.
4. **CORS Settings**: 
   - **Important**: You must enable CORS in the Cloudant dashboard to allow your web app to connect.
   - Set CORS to `Allow all domains (*)` for testing, or specify your deployment URL.
5. **Connection URL**: 
   - Use the following format in the SLOTH Settings view:
     `https://apikey:{YOUR_API_KEY}@{YOUR_HOST_URL}/{DATABASE_NAME}`
   - Example: `https://apikey:abc123xyz@a1b2c3d4.cloudantnosqldb.appdomain.cloud/derby_attendance`

### Troubleshooting Sync
- Ensure the URL starts with `https://`.
- Check browser console for CORS errors.
- Verify the database name exists on the remote server.
