1. Clone this respository
2. Copy or move the `.env.example` file to `.env`.
3. Update the new `.env` file with your environment specific settings
4. Run `composer install` to have composer install all of Raspberium's dependencies 
  * This may take a little bit, so maybe take a short dance break.
5. Add the laravel cron job to the root user's crontab.
  * `* * * * * php /path/to/raspberium/artisan schedule:run >> /dev/null 2>&1`


