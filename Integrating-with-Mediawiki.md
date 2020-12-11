Restarters can integrate with a MediaWiki installation.

If enabled, when logging in to Restarters, users are automatically created an account on, and/or logged in to, the MediaWiki install.

## .env settings required

- `FEATURE__WIKI_INTEGRATION=true`
- `WIKI_URL` points at your local MediaWiki install
- `WIKI_APIUSER` and `WIKI_APIPASSWORD` set to match that of a user on MediaWiki that has `administrator` role

## MediaWiki config

- the domain at which you install MediaWiki should match that of the Laravel application plus a subdomain of `wiki`
  - this ensures that the session cookie can be set to log you in
- see https://github.com/therestartproject/wiki-utils for more info

## TODO

- Might make life easier to have all this Dockerised