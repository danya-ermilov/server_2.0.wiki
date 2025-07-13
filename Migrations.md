### 🛠 Alembic Commands

#### Create new migration (after model changes)
```bash
alembic revision --autogenerate -m "Description of changes"
```
### Apply all pending migrations
```bash
alembic upgrade head
```
### Revert last migration
```bash
alembic downgrade -1
```