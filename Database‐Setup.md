# Database Setup

FluxForge supports SQLite and MySQL/MariaDB for data storage.

---

## SQLite (Default)

SQLite requires no configuration. On first startup FluxForge creates a `fluxforge.db` file in `plugins/FluxForge/`. Everything works out of the box.

---

## MySQL / MariaDB

### 1. Create a Database

Create a database and user for FluxForge on your MySQL/MariaDB server:

```sql
CREATE DATABASE fluxforge;
CREATE USER 'fluxforge'@'localhost' IDENTIFIED BY 'yourpassword';
GRANT ALL PRIVILEGES ON fluxforge.* TO 'fluxforge'@'localhost';
FLUSH PRIVILEGES;
```

### 2. Configure FluxForge

Update `plugins/FluxForge/config.yml`:

```yaml
database:
  type: mysql
  mysql:
    host: localhost
    port: 3306
    database: fluxforge
    username: fluxforge
    password: yourpassword
    pool-size: 10
```

### 3. Restart

Restart the server. FluxForge will connect to MySQL and create the required tables automatically.

---

## Migrating from SQLite to MySQL

If you have existing data in SQLite and want to switch to MySQL:

1. Configure your MySQL credentials in `config.yml` as shown above but **leave `type` as `sqlite` for now**
2. Run `/ff migratedb confirm` - this copies all data from SQLite to MySQL
3. Change `database.type` to `mysql` in `config.yml`
4. Restart the server

Your SQLite file is not deleted during migration and can serve as a backup.

---

## Pool Size

The `pool-size` setting controls how many simultaneous MySQL connections HikariCP maintains. For most servers the default of 10 is fine. SQLite always uses a single connection regardless of this setting.