# Running docker postgis

```
sudo docker run --name {container_name} -e POSTGRES_PASSWORD={password} -e POSTGRES_USER={username} -e POSTGRES_DB={database_name} -p 5432:5432 -d mdillon/postgis
```

# Running psql in containerized postgres

```
sudo docker run -it --link {container_name}:postgres --rm postgres sh -c 'exec psql -h "$POSTGRES_PORT_5432_TCP_ADDR" -p "$POSTGRES_PORT_5432_TCP_PORT" -U {username}'
```