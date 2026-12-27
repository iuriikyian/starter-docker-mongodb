# starter-docker-mongodb

Local MongoDB database Mongo Express database management UI as docker containers.

Containers:

- mongodb
- mongo-express

## Management scripts

| Script      | Functionality                                           |
| ----------- | ------------------------------------------------------- |
| 01-up.sh    | pull docker images and starts mongodb and mongo-express |
| 02-down.sh  | Stops the database and management UI                    |
| 03-clean.sh | removes all related resources and docker images         |

## Default credentials

| Service       | Credentials      | Environment Variables       |
| ------------- | ---------------- | --------------------------- |
| mongodb       | admin / changeme | MONGO_USER / MONGO_PASSWORD |
| mongo-express | admin / changeme | WEB_USER / WEB_PASSWORD     |

The default credentials can be changed with the corresponding environment variables.

**Special characters:** avoid characters such as `@ : / ? # %` in the database username and password, because they break the connection URL.

**Changing the database password later:** MongoDB applies it only when the data volume is empty. `docker compose down -v` resets it, but **deletes all your data**.

To use your own passwords, put a `.env` file next to the compose file before the first start:

```
MONGO_USER=admin
MONGO_PASSWORD=your-db-password
WEB_USER=admin
WEB_PASSWORD=your-web-password
```

## Service endpoints

| Service       | Endpoint / Connection String                                      |
| ------------- | ----------------------------------------------------------------- |
| mongodb       | mongodb://admin:changeme@localhost:27017/&lt;db>?authSource=admin |
| mongo-express | http://localhost:8081                                             |

Both ports are open only to your own machine.

&lt;db> - your database name insode MongoDB.
