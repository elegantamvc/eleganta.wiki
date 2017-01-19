`config.json`
wrapper for .env style environment variables to avoid race conditions

`storage.json`
configuration for where to save files (uploaded, mostly). Can have local data or some sort of API connection

`cache.json`
everything we need for our cache

`queue.json`
long running tasks will need queues; this will help configure that

`mail.json`
mail driver config

`database.json`
Database configurations