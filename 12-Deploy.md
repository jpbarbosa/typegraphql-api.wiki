# Deploy

#### Add Postgres

```bash
yarn add pg
```

#### Create new app

```bash
heroku create
```

#### Add Postgres

```bash
heroku addons:create heroku-postgresql:hobby-dev
```

#### Config

```bash
heroku config:set \
       NODE_ENV=staging \
       TYPEORM_DRIVER_EXTRA='{"ssl":{"rejectUnauthorized":false}}' \
       TYPEORM_DROP_SCHEMA=true \
       TYPEORM_ENTITIES='build/entities/*.js' \
       TYPEORM_SYNCHRONIZE=true \
       TYPEORM_URL=`heroku config:get DATABASE_URL`
```

#### Add deploy changes to Git

```bash
git add .
git commit -m "Deploy"
```

#### Deploy

```bash
git push heroku main
```

#### Open

```bash
heroku open
```