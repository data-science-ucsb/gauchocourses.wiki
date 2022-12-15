## Starting the dev environment

### First-time setup

If this is your very first time running the app locally, run `npm install` from the `frontend` directory to install the Node.js dependencies.

Also, you'll need to set these environment variables for the UCSB API and the Google OAuth app. These are secret values, so don't check them into the code. You can get these from your project manager.

- `GAUCHOCOURSES_PROXY_API_KEY_VALUE`
- `GOOGLE_OAUTH_CLIENT_ID_DEV`
- `GOOGLE_OAUTH_CLIENT_SECRET_DEV`

These are read from the env vars at runtime, see the `application.properties` files in the [`resources/`](https://github.com/data-science-ucsb/gauchocourses/tree/main/backend/src/main/resources) directory for more context.

### Running the dev servers

From the frontend directory, run `npm run dev`. This will start a local development server at [`http://localhost:8080`](http://localhost:8080). This is the [webpack dev server]((https://webpack.js.org/configuration/dev-server/)), and it will hot reload your changes to any files under `frontend/` when you save them. The configuration for this is in `frontend/vue.config.js`.

The `npm run dev` command also starts the backend at [`http://localhost:8088`](http://localhost:8088). Notice that this port is different from the one used by the Webpack dev server. Your terminal will show the output for both of these processes.

> The API requests made by the frontend are intercepted by the webpack dev server and proxied to `localhost:8080`.

### Authentication/authorization on the local dev environment

If you want to test any authentication flows locally, you will need to go to the backend server on port 8088 and authenticate there. Then you can jump back to port 8080 for the hot reloading. This is because the authentication is session-based, so once you are logged in on port 8088, the auth cookie will be sent along with any requests to the backend server since both servers are on port 8080.

## Contributing 

Once your local development servers are running, follow the process below to get your work done.

1. Create out or check out a feature branch
1. Make your changes
1. Add unit tests for any new components, classes, or methods. 
1. Publish your banch and open a Pull Request to master
  1. The CI pipeline will run a full build and test of your PR. If the check fails, the PR will be blocked. The PR check will re-run if you push more commits to the PR.
1. Request a PR review from someone on the team
1. make any requested changes