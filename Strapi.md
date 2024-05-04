# Minimum configuration for local usage

## SQLite

Create local database file

```
mkdir .tmp
> .tmp/data.db
```
Modify or create your .env

```sh
HOST=0.0.0.0
PORT=1337
APP_KEYS="toBeModified1,toBeModified2"
API_TOKEN_SALT=tobemodified
ADMIN_JWT_SECRET=tobemodified
TRANSFER_TOKEN_SALT=tobemodified
JWT_SECRET=tobemodified
DATABASE_CLIENT=sqlite
DATABASE_FILENAME=.tmp/data.db
```

After that you'll be able to access `localhost:1337/admin`, which will prompt you to create an account (locally).

# Permissions

You need to allow "find/findOne" permissions to be able to use strapi's API.

```
Users & Permissions pĺugin -> Roles -> Public -> Permissions -> [content_type_name] -> find/findOne
```

You need to do that for every content type you wish to expose.

<details>
  <summary>API permissions</summary>
  <img src="https://github.com/Transites/monorepo/assets/41664930/498578f5-9835-43bd-a842-0b8133ebce6d"/>
</details>