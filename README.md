# Database Connection & Backend Architecture

Beginner-friendly notes on how a Python backend application communicates with PostgreSQL using FastAPI, SQLAlchemy and Psycopg.

## Topics Covered

1. **PostgreSQL & SQL Basics**
   - Databases, tables, rows and columns
   - Creating tables and executing SQL queries

2. **SQLAlchemy**
   - What SQLAlchemy is
   - ORM (Object Relational Mapping)
   - SQLAlchemy models and table creation
   - `Base.metadata.create_all()` and its limitations

3. **Psycopg**
   - What a database driver does
   - How Psycopg communicates with PostgreSQL
   - Using Psycopg with or without SQLAlchemy

4. **SQLAlchemy Models vs Pydantic Schemas**
   - Database representation vs API data validation
   - Responsibilities of each

5. **Backend Project Structure**
   - Routers
   - Services
   - Repositories
   - Models and schemas
   - Database configuration and migrations

6. **Database Connection Management**
   - Engine
   - Connection
   - Session
   - `sessionmaker` and `get_db()`
   - Basic transaction handling

7. **Complete API-to-Database Flow**
   - HTTP request handling
   - Pydantic validation
   - Service and repository layers
   - SQLAlchemy, Psycopg and PostgreSQL
   - Preparing the API response

## Technology Stack

| Technology | Purpose |
|---|---|
| FastAPI | Backend API framework |
| PostgreSQL | Relational database |
| SQLAlchemy | ORM and database toolkit |
| Psycopg | PostgreSQL Python driver |
| Pydantic | Data validation |
| Alembic | Database schema migrations |

## Learning Objective

Understand the responsibilities of each component and follow how a request travels from a FastAPI endpoint to PostgreSQL and back.

These notes focus on foundational concepts and practical backend architecture.



