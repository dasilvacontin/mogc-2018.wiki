# Persistence:

- Dumping world state into file as JSON at intervals, and uploading it to Amazon S3. Downloading it upon server bootup and using it to populate the game world. Helps with keeping a consistent state of the world, when too much of its state could change at the same time. https://devcenter.heroku.com/articles/s3-upload-node#setting-up-the-app-side-node-code

- SQL database. Upon character log in / log out. https://devcenter.heroku.com/articles/heroku-postgresql#connecting-in-node-js