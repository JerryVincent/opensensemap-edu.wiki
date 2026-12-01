<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Getting Started</h1>
<h2>Prerequisites</h2>
<ul>
<li><strong>Java 21</strong> (JDK)</li>
<li><strong>Maven</strong> 3.9+</li>
<li><strong>PostgreSQL</strong> 17</li>
<li><strong>Git</strong></li>
</ul>
<h2>1. Clone the Repository</h2>
<pre><code class="language-bash">git clone https://github.com/JerryVincent/opensensemap-edu.git
cd opensensemap-edu
</code></pre>
<h2>2. Set Up the Database</h2>
<p>Create a PostgreSQL database and user:</p>
<pre><code class="language-sql">CREATE DATABASE opensensemap_edu;
CREATE USER edu_admin WITH PASSWORD 'your_password';
GRANT ALL PRIVILEGES ON DATABASE opensensemap_edu TO edu_admin;
</code></pre>
<h2>3. Configure Application Properties</h2>
<p>Edit <code>src/main/resources/application.properties</code> with your local database credentials:</p>
<pre><code class="language-properties">spring.datasource.url=jdbc:postgresql://localhost:5432/opensensemap_edu
spring.datasource.username=edu_admin
spring.datasource.password=your_password
</code></pre>
<p>The application uses <code>ddl-auto=validate</code> locally, so the schema must already exist. On first setup, temporarily change to <code>ddl-auto=update</code> to let Hibernate create the tables, then switch back to <code>validate</code>.</p>
<h2>4. Build and Run</h2>
<pre><code class="language-bash">mvn clean package -DskipTests
mvn spring-boot:run
</code></pre>
<p>The application starts at <a href="http://localhost:8080/">http://localhost:8080</a>.</p>
<h2>5. Default Users</h2>

Username | Password | Role
-- | -- | --
admin | admin123 | ADMIN
student | student123 | STUDENT


<h2>6. Populate Data</h2>
<h3>Educational Data (Scenarios &amp; Tasks)</h3>
<p>The scenarios and tasks are seeded automatically on first run, or can be inserted manually using the SQL scripts in the repository.</p>
<h3>Sensor Data</h3>
<p>The application uses real sensor data from the openSenseMap API. To populate the device, sensor, and measurement tables:</p>
<ol>
<li>Use the openSenseMap API to fetch device data</li>
<li>Or import from CSV exports using <code>psql \copy</code></li>
</ol>
<p>See the [[Deployment]] page for detailed data migration steps.</p>
<h2>7. Database Views</h2>
<p>The application uses three database views that must be created:</p>
<pre><code class="language-sql">CREATE OR REPLACE VIEW view_devices AS
SELECT id, name, exposure, model, latitude, longitude, created_at, updated_at
FROM device;

CREATE OR REPLACE VIEW view_sensors AS
SELECT s.id, s.title, s.unit, s.sensor_type,
       s.device_id, d.name AS device_name
FROM sensor s
JOIN device d ON s.device_id = d.id;

CREATE OR REPLACE VIEW view_recent_measurements AS
SELECT m.value, m.time,
       s.title AS sensor_title, s.unit, s.id AS sensor_id,
       d.name AS device_name, d.latitude, d.longitude
FROM measurement m
JOIN sensor s ON m.sensor_id = s.id
JOIN device d ON s.device_id = d.id
WHERE m.time &gt;= NOW() - INTERVAL '24 hours'
ORDER BY m.time DESC;
</code></pre></body></html><!--EndFragment-->
</body>
</html># Getting Started

## Prerequisites

- **Java 21** (JDK)
- **Maven** 3.9+
- **PostgreSQL** 17
- **Git**

## 1. Clone the Repository

```bash
git clone https://github.com/JerryVincent/opensensemap-edu.git
cd opensensemap-edu
```

## 2. Set Up the Database

Create a PostgreSQL database and user:

```sql
CREATE DATABASE opensensemap_edu;
CREATE USER edu_admin WITH PASSWORD 'your_password';
GRANT ALL PRIVILEGES ON DATABASE opensensemap_edu TO edu_admin;
```

## 3. Configure Application Properties

Edit `src/main/resources/application.properties` with your local database credentials:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/opensensemap_edu
spring.datasource.username=edu_admin
spring.datasource.password=your_password
```

The application uses `ddl-auto=validate` locally, so the schema must already exist. On first setup, temporarily change to `ddl-auto=update` to let Hibernate create the tables, then switch back to `validate`.

## 4. Build and Run

```bash
mvn clean package -DskipTests
mvn spring-boot:run
```

The application starts at [http://localhost:8080/](http://localhost:8080).

## 5. Default Users

| Username | Password | Role |
|----------|----------|------|
| admin | admin123 | ADMIN |
| student | student123 | STUDENT |

## 6. Populate Data

### Educational Data (Scenarios & Tasks)

The scenarios and tasks are seeded automatically on first run, or can be inserted manually using the SQL scripts in the repository.

### Sensor Data

The application uses real sensor data from the openSenseMap API. To populate the device, sensor, and measurement tables:

1. Use the openSenseMap API to fetch device data
2. Or import from CSV exports using `psql \copy`

See the [[Deployment]] page for detailed data migration steps.

## 7. Database Views

The application uses three database views that must be created:

```sql
CREATE OR REPLACE VIEW view_devices AS
SELECT id, name, exposure, model, latitude, longitude, created_at, updated_at
FROM device;

CREATE OR REPLACE VIEW view_sensors AS
SELECT s.id, s.title, s.unit, s.sensor_type,
       s.device_id, d.name AS device_name
FROM sensor s
JOIN device d ON s.device_id = d.id;

CREATE OR REPLACE VIEW view_recent_measurements AS
SELECT m.value, m.time,
       s.title AS sensor_title, s.unit, s.id AS sensor_id,
       d.name AS device_name, d.latitude, d.longitude
FROM measurement m
JOIN sensor s ON m.sensor_id = s.id
JOIN device d ON s.device_id = d.id
WHERE m.time >= NOW() - INTERVAL '24 hours'
ORDER BY m.time DESC;
```