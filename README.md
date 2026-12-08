# World Cup Database

A relational database project built using PostgreSQL, SQL, and Bash scripting to store, organize, and analyze FIFA World Cup game statistics.

The project focuses on managing tournament information, including participating teams, match results, tournament rounds, and goals scored. It uses relational database structures and SQL queries to retrieve meaningful statistics and analyze historical World Cup match data.

## Project Overview

The World Cup Database provides a structured way to manage and analyze football tournament results.

The system organizes information into two main database tables: teams and games. Each game record stores the tournament year, competition round, participating teams, and goals scored by each team.

Bash scripts are used to automate data insertion and execute SQL queries, allowing users to retrieve statistics directly from the PostgreSQL database.

The project demonstrates how relational databases can be used to store structured sports data and perform analytical queries.

## Features

- **Team Management:** Store and organize participating national football teams.
- **Game Records:** Maintain information about tournament matches, including the year, round, and final scores.
- **Data Import Automation:** Use Bash scripting to read CSV data and populate PostgreSQL tables.
- **Duplicate Prevention:** Use SQL conflict handling to prevent duplicate team records.
- **Tournament Statistics:** Calculate total goals, average goals, and the highest number of goals scored in a single game.
- **Historical Analysis:** Retrieve tournament results and identify champions from available records.
- **Team Search:** Search for teams based on their names.
- **Relational Database:** Connect match records with team records using foreign key relationships.

## Technologies Used

- **PostgreSQL:** Relational database management system for storing tournament data.
- **SQL:** Used for data insertion, aggregation, filtering, and relational queries.
- **Bash:** Automates CSV data processing and database operations.
- **CSV:** Provides structured source data for importing World Cup match records.

## Database Structure

The project uses two primary relational tables.

### 1. teams

Stores information about participating national football teams.

| Column | Description |
|---|---|
| team_id | Unique team identifier |
| name | Name of the national football team |

The team name has a unique constraint to prevent duplicate records.

### 2. games

Stores match information and tournament results.

| Column | Description |
|---|---|
| game_id | Unique game identifier |
| year | Year of the tournament |
| round | Tournament stage |
| winner_id | References the winning team |
| opponent_id | References the opposing team |
| winner_goals | Goals scored by the winning team |
| opponent_goals | Goals scored by the opposing team |

The `winner_id` and `opponent_id` columns reference the `teams` table through foreign key relationships.

This structure avoids repeatedly storing team names in every game record and maintains consistency across the database.

## SQL Queries and Data Analysis

The project includes several SQL queries that demonstrate how to retrieve and analyze football statistics.

### Statistical Queries

- Calculate the total number of goals scored by winning teams.
- Calculate the total number of goals scored by both teams across all recorded games.
- Calculate the average number of goals scored by winning teams.
- Calculate average goals rounded to two decimal places.
- Determine the average total goals per game.
- Identify the highest number of goals scored by a team in a single game.
- Count matches where the winning team scored more than two goals.

### Tournament Queries

- Retrieve the winner of the 2018 World Cup Final.
- Identify teams that participated in the 2014 Eighth-Final round.
- Retrieve all unique winning team names.
- Display tournament champions alongside their corresponding years.
- Search for teams whose names begin with a specific prefix.

These queries demonstrate the use of SQL aggregate functions, JOIN operations, filtering, sorting, and pattern matching.

## Project Structure

```text
World-Cup-Database/
│
├── insert_data.sh
├── queries.sh
├── worldcup.sql
└── README.md
```

| File | Description |
|---|---|
| insert_data.sh | Reads CSV records and inserts teams and game information into PostgreSQL |
| queries.sh | Executes SQL queries to generate World Cup statistics and tournament information |
| worldcup.sql | PostgreSQL database dump containing tables, relationships, constraints, and sample records |
| README.md | Project documentation |

## Installation and Setup

### Prerequisites

Make sure the following tools are installed:

- PostgreSQL
- Bash
- PostgreSQL command-line utility (`psql`)
- CSV dataset named `games.csv`

### 1. Clone the Repository

```bash
git clone https://github.com/clrkrio-dev/World-Cup-Database.git
```

Navigate to the project directory:

```bash
cd World-Cup-Database
```

### 2. Set Up the Database

Import the SQL database:

```bash
psql -U freecodecamp -f worldcup.sql
```

This creates the `worldcup` database and initializes the required tables and sample records.

Note: The SQL dump includes a `DROP DATABASE` statement. Back up any existing database with the same name before importing.

### 3. Prepare the CSV Dataset

The `insert_data.sh` script expects a file named `games.csv` in the project directory.

The CSV file should contain the following columns:

```csv
year,round,winner,opponent,winner_goals,opponent_goals
```

Ensure that the dataset is available before executing the import script.

### 4. Insert Dataset Records

Make the script executable:

```bash
chmod +x insert_data.sh
```

Run the data insertion script:

```bash
./insert_data.sh
```

The script performs the following operations:

1. Clears existing game and team records.
2. Reads the CSV dataset.
3. Inserts unique team names into the `teams` table.
4. Retrieves the corresponding team IDs.
5. Inserts game records into the `games` table.

### 5. Execute SQL Queries

Make the query script executable:

```bash
chmod +x queries.sh
```

Run the statistics and analysis queries:

```bash
./queries.sh
```

The script connects to the `worldcup` database using the PostgreSQL username `freecodecamp`.

Configure your PostgreSQL authentication accordingly.

## Learning Objectives

This project demonstrates practical experience with:

- Relational database design
- PostgreSQL database management
- SQL SELECT, INSERT, and TRUNCATE statements
- INNER JOIN operations
- Aggregate functions such as SUM, AVG, MAX, and COUNT
- DISTINCT and ORDER BY
- SQL filtering using WHERE and LIKE
- Primary keys and foreign keys
- Database normalization concepts
- CSV data processing
- Bash scripting and automation
- Data analysis using SQL queries

## Author

**John Clarke Ballega**

Information Technology Student | Aspiring Machine Learning Engineer & Full-Stack Developer

GitHub: [@clrkrio-dev](https://github.com/clrkrio-dev)

## Credits

These projects were completed as part of the **[freeCodeCamp](https://www.freecodecamp.org/)** curriculum.

Special thanks to freeCodeCamp for providing the learning resources, project requirements, and hands-on exercises that helped develop my skills in Bash scripting, PostgreSQL, database management, and SQL.

Visit [freeCodeCamp](https://www.freecodecamp.org/) to explore their free programming courses and certifications.

This project was developed as part of my hands-on learning experience in PostgreSQL, relational database management, SQL data analysis, and Bash scripting.
