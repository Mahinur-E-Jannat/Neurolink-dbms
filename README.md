
# NeuroLink DBMS – Human Memory & Emotion Mapping

A MySQL-based database project designed to organize human memory records, associated life events, emotions, and related information using relational database concepts.

## Overview

NeuroLink is an academic Database Management System (DBMS) project that explores how memories and emotions can be structured, stored, connected, and analyzed through a relational database.

The system maintains memory records with associated events, emotional classifications, tags, and related sensor information.

## Key Features

- **Memory Management:** Store memories with descriptions, dates, vividness, and emotional intensity.
- **Emotion Classification:** Categorize emotions using valence and arousal levels.
- **Event Association:** Connect memories with personal, academic, social, and other events.
- **Memory Tagging:** Organize memories using a many-to-many tagging relationship.
- **Therapy Session Management:** Maintain therapist and session records.
- **Sensor Data Storage:** Store associated heart-rate and face-emotion-score records.
- **Automated Trigger:** Generate a follow-up therapy session when an updated memory has low vividness.
- **Stored Procedure:** Retrieve the top five memories based on emotional intensity and vividness.
- **Custom SQL Function:** Calculate a weighted emotion index.
- **Database View:** Combine memory, person, event, and emotion information for easier analysis.

## Database Architecture

The database consists of nine relational tables:

| Table | Purpose |
|---|---|
| Person | Stores personal information |
| Event | Stores life events |
| Emotion | Stores emotion classifications |
| MemoryLog | Stores memory records |
| Tag | Stores memory tags |
| MemoryTag | Connects memories and tags |
| Therapist | Stores therapist information |
| TherapySession | Stores therapy sessions |
| SensorData | Stores associated sensor observations |

### Entity Relationship Diagram

![Neurolink ER Diagram](ER_Diagram.jpg)
### Database Schema

![Database Schema](Schema.png)

## Technologies Used

- MySQL
- SQL
- Relational Database Design
- Entity-Relationship Modeling
- Primary and Foreign Keys
- Joins and Subqueries
- Aggregate Functions
- Triggers
- Stored Procedures
- User-Defined Functions
- Database Views

## Getting Started

### Prerequisites

- MySQL Server
- MySQL Workbench (recommended) or MySQL command-line client

### Installation

1. Clone the repository:

   `git clone https://github.com/Mahinur-E-Jannat/Neurolink-dbms.git`

2. Open the project folder.

3. Open `Neurolink.sql` using MySQL Workbench.

4. Execute the SQL script.

**Important:** The SQL script begins by dropping and recreating the `Neurolink` database. Back up any existing database with that name before execution.

### Example Queries

Retrieve the top five memories:

```sql
CALL get_top_memories(1);
```

View memory and emotion records:

```sql
SELECT *
FROM MemoryEmotionView
ORDER BY emotional_intensity DESC
LIMIT 10;
```

Calculate the emotion index:

```sql
SELECT person_id, name,
       person_emotion_index(person_id) AS emotion_index
FROM Person;
```

## Project Limitations

- This version focuses on database implementation rather than a complete application interface.
- Sensor values are stored in the database; live sensor collection and AI-based emotion recognition are not implemented in this version.
- The weighted emotion index is a project-defined calculation, not a clinically validated measurement.

## Future Improvements

- Develop a web-based interface.
- Add interactive memory and emotion visualizations.
- Improve database validation and automation.
- Integrate real-time sensor data collection.
- Explore machine-learning-based emotion analysis as a separate extension.

## Author

**Mahinur E Jannat**

GitHub: https://github.com/Mahinur-E-Jannat

---

Academic DBMS Project
