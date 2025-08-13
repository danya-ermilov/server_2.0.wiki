Turn on the db
```bash
sudo systemctl start postgresql
```
Create db
```bash
psql -U postgres -h localhost
create database server_2_test
```
Connect to db
```bash
psql -U postgres -d server_2 -h localhost
```
Then you can write ordinary SQL like
```bash
SELECT * FROM users;
```
Check tables in db
```bash
SELECT tablename FROM pg_tables WHERE schemaname='public';
```

