The trino-cli-runner is a lightweight, Go-based command-line interface designed to enhance the developer experience for Trino. It's a tool built for a modern, automated, and declarative workflow, solving the pain points of manual, interactive query execution.

Features 🚀
Declarative Query Management: Run queries from a SQL file, not just the command line. This allows for a version-controlled, collaborative workflow.

Parameterized Queries: Inject variables into SQL queries at runtime, making them reusable and flexible.

Pre-Execution Validation ("Dry Run"): A validate command that runs an EXPLAIN on a query to check for syntax errors without executing it.

Multi-Query Execution: The tool can read a single SQL file containing multiple queries and execute them sequentially.

Custom Output Formatting: Get query results in different formats (e.g., JSON, CSV) for easy integration with other tools.

Design & Architecture
Problem Statement
The standard Trino CLI is a great tool for interactive sessions, but it's not well-suited for a modern data engineering workflow. It lacks declarative features for managing queries as code, and its manual, interactive nature is inefficient for a CI/CD pipeline.

Solution Overview
The trino-cli-runner is a standalone, Go-based CLI that provides a feature-rich interface for running SQL queries against Trino. It acts as a wrapper for the Trino API, providing a set of commands for a more streamlined workflow.

Architecture Flow
The architecture is a simple, standalone CLI that acts as a wrapper for the Trino API.

+-------------------+      +-------------------+      +-------------------+
| User              | ---> | Go-based CLI      | ---> | Trino API         |
| (trino-cli-runner)|      | (Trino API Client)|      | (Trino Coordinator)|
+-------------------+      +-------------------+      +-------------------+
      |                        |                               |
      | (1) Command line       | (2) Parse and validate query  | (3) Execute query
      V                        V                               V
+-------------------+      +-------------------+      +-------------------+
| SQL File          | <--- | Query Runner      | <--- | Trino Cluster     |
| (my-query.sql)    |      | (Go Code)         |      |                   |
+-------------------+      +-------------------+      +-------------------+
Getting Started
Prerequisites
A Trino cluster with API access.

A Go environment (Go 1.22.2 or newer).

Installation
Clone the Repository:
git clone https://github.com/<your-username>/trino-cli-runner.git
cd trino-cli-runner

Build the Binary:
go build -o trino-cli-runner

Usage
Run a query from a file: trino-cli-runner run --file my-query.sql

Run a query with parameters: trino-cli-runner run --file my-query.sql --set start_date=2023-01-01

Validate a query: trino-cli-runner validate --file my-query.sql

Contributing
This is an open-source project, and contributions are highly welcome. To get started, fork this repository, make your changes, and submit a pull request to the main branch with a clear description of your changes.

License
This project is licensed under the Apache 2.0 License.