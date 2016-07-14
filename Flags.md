## PopcornTime flags

Experimental features can be enabled through env variables. The [.env.example](https://github.com/amilajack/popcorn-time-desktop/blob/master/.env.example) provides an explanation for each of the flags and why you might want to enable them.


## Enabling features
Env vars can be read from a `.env` file in the root of the project directory. To enable features, simply `cp .env.example .env` and change the values as you see fit.

**You will need to kill electron and restart it for the flags to take effect**