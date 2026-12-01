<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Architecture</h1>
<h2>Overview</h2>
<p>The openSenseMap Educational Tool is a monolithic Spring Boot application following a layered architecture pattern.</p>
<pre><code>┌─────────────────────────────────────────┐
│            Thymeleaf Views              │
│         (HTML + Bootstrap UI)           │
├─────────────────────────────────────────┤
│             Controllers                 │
│    (ScenarioController, TaskController, │
│     QueryController, AdminController)   │
├─────────────────────────────────────────┤
│              Services                   │
│  (QueryExecutionService, Validation,    │
│   Progress Tracking, Security)          │
├─────────────────────────────────────────┤
│            Repositories                 │
│         (Spring Data JPA)               │
├─────────────────────────────────────────┤
│           PostgreSQL 17                 │
│  (Tables + Views + Sensor Data)         │
└─────────────────────────────────────────┘
</code></pre>
<h2>Project Structure</h2>
<pre><code>src/main/java/com/opensensemap/edu/
├── config/          # Security config, web config
├── connector/       # WebDatabaseConnector (raw JDBC for student queries)
├── controller/      # MVC controllers
├── model/
│   └── entity/      # JPA entities (Scenario, Task, EduUser, etc.)
├── repository/      # Spring Data JPA repositories
└── service/         # Business logic (QueryExecutionService, etc.)

src/main/resources/
├── templates/       # Thymeleaf HTML templates
├── static/          # CSS, JS, images
├── application.properties              # Local config
└── application-production.properties   # Render config
</code></pre>
<h2>Key Components</h2>
<h3>QueryExecutionService</h3>
<p>The core service responsible for:</p>
<ol>
<li><strong>Executing student queries</strong> — Runs SQL via a separate JDBC connection (not through JPA)</li>
<li><strong>Validation</strong> — Compares student results against the sample solution:
<ul>
<li>Row count match</li>
<li>Column count match</li>
<li>Data content comparison</li>
</ul>
</li>
<li><strong>Security</strong> — Two layers of protection:
<ul>
<li><strong>Table blocking</strong>: Queries referencing <code>user</code>, <code>profile</code>, <code>edu_user</code>, <code>user_progress</code>, or <code>query_submission</code> are rejected</li>
<li><strong>Column stripping</strong>: Columns like <code>user_id</code>, <code>apikey</code>, <code>email</code>, <code>password</code>, <code>token</code>, <code>secret</code>, <code>owner_name</code> are automatically removed from results</li>
</ul>
</li>
<li><strong>Display cap</strong> — Results are capped at 500 rows for display, but validation runs against the full result set</li>
</ol>
<h3>WebDatabaseConnector</h3>
<p>A raw JDBC connector used for executing student queries. This is separate from JPA to:</p>
<ul>
<li>Prevent students from modifying data (read-only connection)</li>
<li>Allow arbitrary SELECT queries outside of the entity model</li>
<li>Apply security filtering at the result level</li>
</ul>
<h3>Spring Security</h3>
<p>Role-based access control:</p>
<ul>
<li><strong>STUDENT</strong> — Can view scenarios, execute queries, track progress</li>
<li><strong>ADMIN</strong> — Can manage scenarios, tasks, and view all submissions</li>
</ul>
<h2>Database Schema</h2>
<h3>Educational Tables</h3>

Table | Purpose
-- | --
scenario | Learning scenarios (title, description, difficulty, ordering)
task | SQL tasks within scenarios (description, hints, sample solution, points)
edu_user | Application users (username, password, role)
user_progress | Tracks which tasks each user has completed
query_submission | Logs all query attempts for analytics


<h2>Query Validation Flow</h2>
<pre><code>Student submits query
        │
        ▼
  Is table blocked? ──Yes──▶ Return error
        │ No
        ▼
  Execute student query
        │
        ▼
  Strip sensitive columns
        │
        ▼
  Execute sample solution
        │
        ▼
  Compare results:
  ├── Row count match?
  ├── Column count match?
  └── Data content match?
        │
        ▼
  Return feedback + update progress if correct
</code></pre></body></html><!--EndFragment-->
</body>
</html>