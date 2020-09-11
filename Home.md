## Stack

| Tier      | Technology  |
|:----------|:------------|
| Server    | Ubuntu 18.4 |
| Webserver | Nginx       |
| Back end  | Django      |
| Front end | Vue         |


## Environment Variables

### Front end (Vue)

Environment variables are managed in the front end using .env files located in the `/app/src/` directory. Note that these files _are_ checked into source control, so ensure that no secrets are placed here.

* `.env` is used for local/development builds (compiled into the app by running `$ yarn serve`)
* `.env.production` is used for the production build (compiled into the app by running `$ yarn build`)

Documentation for managing environment variables in a Vue app can be found [here](https://cli.vuejs.org/guide/mode-and-env.html#modes).

### Back end (Django)

Environment variables are managed in the back end using .ini files. An example file containing placeholder values for each environment variable will be checked into source control, but the actual configuration file will be ignored, so this file will need to be managed manually across environments.

* `env.ini` is the config file containing the actual values that is read in the application. This file _is not_ checked into source control, and so it is safe to load in secrets here.
* `example.env.ini` is an example file containing the same keys as the real env.ini file, but with placeholder values for each key. This file _is_ checked into source control, so be sure to never place secrets here.