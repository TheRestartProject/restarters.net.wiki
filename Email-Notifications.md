This is a quick summary of how the email notifications that we generate work.  In-app notifications are processed independently - this is purely about emails.

We queue notifications and process them in the background.  This means that the web front-end is not delayed while we send out email notifications to Mailgun, and so that they can be retried if there is an issue.  The default queue is set to use the database so that they are not lost.

There is a cron job set to run every few minutes which processes the queue.  This uses `queue:listen` rather than `queue:work` so that we don't have to remember to restart it when we release new code (but we do if we change the .env file).  This means there may be a short delay before the emails are sent out, but for our level of traffic this is fine.

Jobs are retried for max 4 days, at which point they are marked as failed, appear in `failed_jobs`, and we’re alerted in Sentry.  We check Sentry regularly and should investigate and resolve any issues.
