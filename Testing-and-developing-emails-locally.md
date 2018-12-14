As of version X.X, emails are sent via a queue.

To test emails sent via the queue, run

    php artisan queue:work --tries=3

to start a test queue.

Or, to turn off the queue altogether if your local development environment, change the queue driver setting to sync in your local `.env`:

    QUEUE_DRIVER=sync