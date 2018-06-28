1. Copy the DB dump into the `data` folder in the root of the repo
2. Un-gzip the file

```sh
gunzip <filename>
```

3. SSH into the vagrant box
```sh
cd vagrant
vagrant ssh
```

4. Switch to `postgres` user
```sh
sudo su postgres
```

5. Create a couple of missing roles
```sh
psql
```
Type the following commands in the postgres DB
```postgres 
create role rsr_read_only;
create role rsr_readonly;
```

6. Delete the old DB and load the new DB

```
dropdb rsr
createdb rsr -E UTF8 -O rsr -T template0
psql -d rsr -1 -f  /var/akvo/rsr/code/data/<filename>
```
