<html>
<body>
<!--StartFragment--><html><head></head><body><h1>openSenseMap Educational Tool</h1>
<p>An interactive web-based platform for learning SQL using real environmental sensor data from the <a href="https://opensensemap.org/">openSenseMap</a> network.</p>
<h2>🎯 Purpose</h2>
<p>This tool helps students learn SQL through hands-on practice with real-world data. Instead of abstract exercises, students explore actual sensor measurements from environmental monitoring stations worldwide — temperature readings, humidity levels, air quality data, and more.</p>
<h2>✨ Key Features</h2>
<ul>
<li><strong>3 Learning Scenarios</strong> — Beginner, Intermediate, and Advanced, with 14 guided SQL tasks</li>
<li><strong>Live SQL Editor</strong> — Write and execute real SQL queries with syntax highlighting</li>
<li><strong>Automatic Validation</strong> — Queries are checked against sample solutions (row count, column count, data content)</li>
<li><strong>Real Sensor Data</strong> — Devices, sensors, and measurements from the openSenseMap network</li>
<li><strong>Progress Tracking</strong> — Track completion across scenarios with points and status</li>
<li><strong>Role-Based Access</strong> — Admin and student roles with appropriate permissions</li>
<li><strong>Security</strong> — Sensitive tables are blocked and sensitive columns are automatically stripped from results</li>
</ul>
<h2>🔗 Links</h2>
<ul>
<li><strong>Live Demo</strong>: <a href="https://opensensemap-edu.onrender.com/">opensensemap-edu.onrender.com</a></li>
<li><strong>Source Code</strong>: <a href="https://github.com/JerryVincent/opensensemap-edu">github.com/JerryVincent/opensensemap-edu</a></li>
</ul>
<h2>🛠 Tech Stack</h2>

Component | Technology
-- | --
Backend | Spring Boot 3.5.7 / Java 21
Database | PostgreSQL 17
Frontend | Thymeleaf + Bootstrap
Security | Spring Security
Deployment | Render.com (Docker)


<h2>📖 Wiki Pages</h2>
<ul>
<li>[[Getting Started]] — Set up the project locally</li>
<li>[[Architecture]] — Technical architecture and project structure</li>
<li>[[Deployment]] — Deploy to Render.com</li>
<li>[[Learning Scenarios]] — Overview of scenarios and tasks</li>
</ul></body></html><!--EndFragment-->
</body>
</html># openSenseMap Educational Tool

An interactive web-based platform for learning SQL using real environmental sensor data from the [[openSenseMap](https://opensensemap.org/)](https://opensensemap.org/) network.

## 🎯 Purpose

This tool helps students learn SQL through hands-on practice with real-world data. Instead of abstract exercises, students explore actual sensor measurements from environmental monitoring stations worldwide — temperature readings, humidity levels, air quality data, and more.

## ✨ Key Features

- **3 Learning Scenarios** — Beginner, Intermediate, and Advanced, with 14 guided SQL tasks
- **Live SQL Editor** — Write and execute real SQL queries with syntax highlighting
- **Automatic Validation** — Queries are checked against sample solutions (row count, column count, data content)
- **Real Sensor Data** — Devices, sensors, and measurements from the openSenseMap network
- **Progress Tracking** — Track completion across scenarios with points and status
- **Role-Based Access** — Admin and student roles with appropriate permissions
- **Security** — Sensitive tables are blocked and sensitive columns are automatically stripped from results

## 🔗 Links

- **Live Demo**: [[opensensemap-edu.onrender.com](https://opensensemap-edu.onrender.com/)](https://opensensemap-edu.onrender.com)
- **Source Code**: [[github.com/JerryVincent/opensensemap-edu](https://github.com/JerryVincent/opensensemap-edu)](https://github.com/JerryVincent/opensensemap-edu)

## 🛠 Tech Stack

| Component | Technology |
|-----------|-----------|
| Backend | Spring Boot 3.5.7 / Java 21 |
| Database | PostgreSQL 17 |
| Frontend | Thymeleaf + Bootstrap |
| Security | Spring Security |
| Deployment | Render.com (Docker) |

## 📖 Wiki Pages

- [[Getting Started]] — Set up the project locally
- [[Architecture]] — Technical architecture and project structure
- [[Deployment]] — Deploy to Render.com
- [[Learning Scenarios]] — Overview of scenarios and tasks