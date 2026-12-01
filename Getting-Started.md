# Getting Started
 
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
 
The application starts at [http://localhost:8080](http://localhost:8080).
 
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
 