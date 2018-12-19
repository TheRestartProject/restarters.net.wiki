As of version X.X, notifications and their emails are sent via a queue.  This prevents any large email jobs from blocking the UI.

## Testing and developing emails locally

To test emails sent via the queue, run

    php artisan queue:work --tries=3

to start a test queue.

Or, to turn off the queue altogether in your local development environment, change the queue driver setting to sync in your local `.env`:

    QUEUE_DRIVER=sync

## Production

On the server, supervisor monitors that the queue is running.

- sudo supervisorctl reread
- sudo supervisorctl update
- sudo supervisorctl start laravel-worker:*