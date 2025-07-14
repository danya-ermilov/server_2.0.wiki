Turn on the db
```bash
sudo systemctl status postgresql
```
Connect to db
```bash
psql -U postgres -d server_2 -h localhost
```
Then you can write ordinary SQL like
```bash
SELECT * FROM users;
```