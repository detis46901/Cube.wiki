# Introduction
These instructions are for installing Cube on a local machine.  If you just want to try out the application for yourself, this is the easiest way to get started.

# Download & Install PostgreSQL
[Download Page](https://www.postgresql.org/download/)

# Download & Install PgAdmin
There are other PostgreSQL administration apps, but these instructions assume this is the one you're working with.
[PostgreSQL Download Page](https://www.pgadmin.org/download/)

# Configure PostGIS
1. open PgAdmin
2. In PgAdmin, create a new database
3. Right click on the database, click "Query Tool..."
4. Paste, "CREATE EXTENSION postgis;" in the query editor and run it (click on the lightning bolt).

# Download & Install Node
[Download Page (use the LTS version)](https://nodejs.org/en/)

# Download & install Git
[Home/Download Page](https://git-scm.com/)

# Install the Cube API
1. Open the Node.js command prompt (from the start menu)
2. Navigate to the folder you want to install the API
3. Type, "git clone
