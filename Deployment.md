<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Deployment</h1>
<p>This guide covers deploying the openSenseMap Educational Tool to <a href="https://render.com/">Render.com</a>.</p>
<h2>Prerequisites</h2>
<ul>
<li>A Render.com account</li>
<li>The repository pushed to GitHub</li>
</ul>
<h2>1. Create a PostgreSQL Database</h2>
<ol>
<li>Go to Render Dashboard → <strong>New → PostgreSQL</strong></li>
<li>Configure:
<ul>
<li><strong>Name</strong>: <code>opensensemap-edu-db</code></li>
<li><strong>Region</strong>: Frankfurt (EU)</li>
<li><strong>Plan</strong>: Free</li>
</ul>
</li>
<li>Click <strong>Create Database</strong></li>
<li>Note the <strong>Internal Database URL</strong> — you'll need it for the web service</li>
</ol>
<h2>2. Create a Web Service</h2>
<ol>
<li>Go to Render Dashboard → <strong>New → Web Service</strong></li>
<li>Connect your GitHub repository</li>
<li>Configure:
<ul>
<li><strong>Name</strong>: <code>opensensemap-edu</code></li>
<li><strong>Region</strong>: Frankfurt (EU)</li>
<li><strong>Runtime</strong>: Docker</li>
<li><strong>Plan</strong>: Free</li>
</ul>
</li>
<li>Add <strong>Environment Variables</strong>:</li>
</ol>

Variable | Value
-- | --
SPRING_PROFILES_ACTIVE | production
SPRING_DATASOURCE_URL | jdbc:postgresql://<host>:5432/<dbname>
SPRING_DATASOURCE_USERNAME | (from database credentials)
SPRING_DATASOURCE_PASSWORD | (from database credentials)


<blockquote>
<p><strong>Important</strong>: Convert the Render database URL from <code>postgres://user:pass@host:port/db</code> to JDBC format: <code>jdbc:postgresql://host:port/db</code>. Use the <strong>internal</strong> host (ending in <code>-a</code>, not <code>-a.frankfurt-postgres.render.com</code>) for the JDBC URL.</p>
</blockquote>
<ol start="5">
<li>Click <strong>Create Web Service</strong></li>
</ol>
<h2>3. Production Configuration</h2>
<p>The file <code>application-production.properties</code> is activated by the <code>SPRING_PROFILES_ACTIVE=production</code> environment variable:</p>
<pre><code class="language-properties">server.port=${PORT:10000}
spring.datasource.url=${SPRING_DATASOURCE_URL}
spring.datasource.username=${SPRING_DATASOURCE_USERNAME}
spring.datasource.password=${SPRING_DATASOURCE_PASSWORD}
spring.jpa.hibernate.ddl-auto=update
spring.datasource.hikari.maximum-pool-size=5
spring.datasource.hikari.minimum-idle=2
spring.thymeleaf.cache=true
spring.flyway.enabled=false
</code></pre>
<p>Key differences from local:</p>
<ul>
<li><code>ddl-auto=update</code> (creates/updates tables automatically)</li>
<li>Smaller connection pool (free tier has limited connections)</li>
<li>Thymeleaf caching enabled</li>
<li>Port defaults to 10000 (Render's default)</li>
</ul>
<h2>4. Insert Educational Data</h2>
<p>After the first deploy creates the schema, connect to the Render database via psql and insert scenarios and tasks:</p>
<pre><code class="language-bash">psql &lt;external-database-url&gt;
</code></pre>
<p>Insert the 3 scenarios and 14 tasks using the migration SQL scripts. See the repository for the full SQL.</p>
<h2>5. Import Sensor Data</h2>
<p>Export from your local database and import into Render using CSV:</p>
<h3>Export (local)</h3>
<pre><code class="language-bash">\copy (SELECT id, name, exposure, model, latitude, longitude, created_at, updated_at, user_id FROM device) TO 'device_export.csv' WITH CSV HEADER ENCODING 'UTF8'
\copy (SELECT id, title, unit, sensor_type, device_id, created_at, updated_at FROM sensor) TO 'sensor_export.csv' WITH CSV HEADER ENCODING 'UTF8'
\copy (SELECT sensor_id, value, time FROM measurement) TO 'measurement_export.csv' WITH CSV HEADER ENCODING 'UTF8'
</code></pre>
<h3>Import (Render)</h3>
<pre><code class="language-bash">\copy device (id, name, exposure, model, latitude, longitude, created_at, updated_at, user_id) FROM 'device_export.csv' WITH CSV HEADER ENCODING 'UTF8'
\copy sensor (id, title, unit, sensor_type, device_id, created_at, updated_at) FROM 'sensor_export.csv' WITH CSV HEADER ENCODING 'UTF8'
\copy measurement (sensor_id, value, time) FROM 'measurement_export.csv' WITH CSV HEADER ENCODING 'UTF8'
</code></pre>
<h3>Create Views</h3>
<pre><code class="language-sql">CREATE OR REPLACE VIEW view_devices AS
SELECT id, name, exposure, model, latitude, longitude, created_at, updated_at FROM device;

CREATE OR REPLACE VIEW view_sensors AS
SELECT s.id, s.title, s.unit, s.sensor_type, s.device_id, d.name AS device_name
FROM sensor s JOIN device d ON s.device_id = d.id;

CREATE OR REPLACE VIEW view_recent_measurements AS
SELECT m.value, m.time, s.title AS sensor_title, s.unit, s.id AS sensor_id,
       d.name AS device_name, d.latitude, d.longitude
FROM measurement m
JOIN sensor s ON m.sensor_id = s.id
JOIN device d ON s.device_id = d.id
WHERE m.time &gt;= NOW() - INTERVAL '24 hours'
ORDER BY m.time DESC;
</code></pre>
<h2>6. Verify</h2>
<p>Visit your Render URL and log in with <code>admin/admin123</code> or <code>student/student123</code>. Check that scenarios load, tasks display, and queries execute against the sensor data.</p>
<h2>Notes</h2>
<ul>
<li>Render's free tier spins down after 15 minutes of inactivity. The first request after spin-down takes ~30 seconds.</li>
<li>The free PostgreSQL database expires after 90 days. Back up your data before then.</li>
<li>Render auto-deploys on every push to the <code>main</code> branch.</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Deployment

This guide covers deploying the openSenseMap Educational Tool to [[Render.com](https://render.com/)](https://render.com).

## Prerequisites

- A Render.com account
- The repository pushed to GitHub

## 1. Create a PostgreSQL Database

1. Go to Render Dashboard → **New → PostgreSQL**
2. Configure:
   - **Name**: `opensensemap-edu-db`
   - **Region**: Frankfurt (EU)
   - **Plan**: Free
3. Click **Create Database**
4. Note the **Internal Database URL** — you'll need it for the web service

## 2. Create a Web Service

1. Go to Render Dashboard → **New → Web Service**
2. Connect your GitHub repository
3. Configure:
   - **Name**: `opensensemap-edu`
   - **Region**: Frankfurt (EU)
   - **Runtime**: Docker
   - **Plan**: Free
4. Add **Environment Variables**:

| Variable | Value |
|----------|-------|
| `SPRING_PROFILES_ACTIVE` | `production` |
| `SPRING_DATASOURCE_URL` | `jdbc:postgresql://<host>:5432/<dbname>` |
| `SPRING_DATASOURCE_USERNAME` | *(from database credentials)* |
| `SPRING_DATASOURCE_PASSWORD` | *(from database credentials)* |

> **Important**: Convert the Render database URL from `postgres://user:pass@host:port/db` to JDBC format: `jdbc:postgresql://host:port/db`. Use the **internal** host (ending in `-a`, not `-a.frankfurt-postgres.render.com`) for the JDBC URL.

5. Click **Create Web Service**

## 3. Production Configuration

The file `application-production.properties` is activated by the `SPRING_PROFILES_ACTIVE=production` environment variable:

```properties
server.port=${PORT:10000}
spring.datasource.url=${SPRING_DATASOURCE_URL}
spring.datasource.username=${SPRING_DATASOURCE_USERNAME}
spring.datasource.password=${SPRING_DATASOURCE_PASSWORD}
spring.jpa.hibernate.ddl-auto=update
spring.datasource.hikari.maximum-pool-size=5
spring.datasource.hikari.minimum-idle=2
spring.thymeleaf.cache=true
spring.flyway.enabled=false
```

Key differences from local:
- `ddl-auto=update` (creates/updates tables automatically)
- Smaller connection pool (free tier has limited connections)
- Thymeleaf caching enabled
- Port defaults to 10000 (Render's default)

## 4. Insert Educational Data

After the first deploy creates the schema, connect to the Render database via psql and insert scenarios and tasks:

```bash
psql <external-database-url>
```

Insert the 3 scenarios and 14 tasks using the migration SQL scripts. See the repository for the full SQL.

## 5. Import Sensor Data

Export from your local database and import into Render using CSV:

### Export (local)

```bash
\copy (SELECT id, name, exposure, model, latitude, longitude, created_at, updated_at, user_id FROM device) TO 'device_export.csv' WITH CSV HEADER ENCODING 'UTF8'
\copy (SELECT id, title, unit, sensor_type, device_id, created_at, updated_at FROM sensor) TO 'sensor_export.csv' WITH CSV HEADER ENCODING 'UTF8'
\copy (SELECT sensor_id, value, time FROM measurement) TO 'measurement_export.csv' WITH CSV HEADER ENCODING 'UTF8'
```

### Import (Render)

```bash
\copy device (id, name, exposure, model, latitude, longitude, created_at, updated_at, user_id) FROM 'device_export.csv' WITH CSV HEADER ENCODING 'UTF8'
\copy sensor (id, title, unit, sensor_type, device_id, created_at, updated_at) FROM 'sensor_export.csv' WITH CSV HEADER ENCODING 'UTF8'
\copy measurement (sensor_id, value, time) FROM 'measurement_export.csv' WITH CSV HEADER ENCODING 'UTF8'
```

### Create Views

```sql
CREATE OR REPLACE VIEW view_devices AS
SELECT id, name, exposure, model, latitude, longitude, created_at, updated_at FROM device;

CREATE OR REPLACE VIEW view_sensors AS
SELECT s.id, s.title, s.unit, s.sensor_type, s.device_id, d.name AS device_name
FROM sensor s JOIN device d ON s.device_id = d.id;

CREATE OR REPLACE VIEW view_recent_measurements AS
SELECT m.value, m.time, s.title AS sensor_title, s.unit, s.id AS sensor_id,
       d.name AS device_name, d.latitude, d.longitude
FROM measurement m
JOIN sensor s ON m.sensor_id = s.id
JOIN device d ON s.device_id = d.id
WHERE m.time >= NOW() - INTERVAL '24 hours'
ORDER BY m.time DESC;
```

## 6. Verify

Visit your Render URL and log in with `admin/admin123` or `student/student123`. Check that scenarios load, tasks display, and queries execute against the sensor data.

## Notes

- Render's free tier spins down after 15 minutes of inactivity. The first request after spin-down takes ~30 seconds.
- The free PostgreSQL database expires after 90 days. Back up your data before then.
- Render auto-deploys on every push to the `main` branch.