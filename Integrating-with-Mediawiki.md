Restarters can integrate with a MediaWiki installation.

If enabled, when logging in to Restarters, users are automatically created an account on, and/or logged in to, the MediaWiki install.

## .env settings required

- `FEATURE__WIKI_INTEGRATION=true`
- `WIKI_URL` points at your local MediaWiki install
- `WIKI_APIUSER` and `WIKI_APIPASSWORD` set to match that of a user on MediaWiki that has `administrator` role

## Logging in 

If the automatic log in is being problematic, and you just want to log in to see how something looks when authenticated, you can log in direct at /Special:UserLogin.

## MediaWiki config

- the domain at which you install MediaWiki should match that of the Laravel application plus a subdomain of `wiki`
  - this ensures that the session cookie can be set to log you in
- see https://github.com/therestartproject/wiki-utils for more info

## Running with Docker.

1. Create a mediawiki.yml file containing this:

`    # MediaWiki with MariaDB`
    `#`
    `# Access via "http://localhost:8080"`
    `#   (or "http://$(docker-machine ip):8080" if using docker-machine)`
    `version: '3'`
    `services:`
      `mediawiki:`
        `image: mediawiki`
        `restart: always`
        `ports:`
          `- 8080:80`
        `links:`
          `- database`
        `volumes:`
          `- /var/www/html/images`
          `# After initial setup, download LocalSettings.php to the same directory as`
          `# this yaml and uncomment the following line and use compose to restart`
          `# the mediawiki service`
          `# - ./LocalSettings.php:/var/www/html/LocalSettings.php`
      `database:`
        `image: mariadb`
        `restart: always`
        `environment:`
          `# @see https://phabricator.wikimedia.org/source/mediawiki/browse/master/includes/DefaultSettings.php`
          `MYSQL_DATABASE: my_wiki`
          `MYSQL_USER: wikiuser`
          `MYSQL_PASSWORD: example`
          `MYSQL_RANDOM_ROOT_PASSWORD: 'yes'`

2. docker-compose -f mediawiki.yml up
3. Go to http://localhost:8080 and go through setup.  More detail required here, but use the details above and a username of your choice.
4. This will give you a LocalSettings.php.  Make sure it has database prefix of mw_
3. Copy and decrypt an SQL backup of the wiki, e.g. to wiki.sql.
4. docker cp wiki.sql <DB container>:/tmp/
5. docker exec -it <DB container> bash
6. mysql -u wikiuser -p my_wiki < /tmp/wiki.sql
5. docker exec -it <wiki container> bash
6. cd /var/www/html/maintenance
7. php update.php
8. cd ..
9. cp composer.local.json-sample composer.local.json
10. apt-get update ; apt-get install vim wget
11. Edit composer.local.json and 
`{`
  `"require": {`
     `"mediawiki/chameleon-skin": "2.1.0"`
  `}`
`}`
12. wget https://getcomposer.org/composer-1.phar ; mv composer-1.phar composer.phar
12. Connect to wiki on http://localhost:8080/

Might need to go to SpecialPages login as SSO won't work.