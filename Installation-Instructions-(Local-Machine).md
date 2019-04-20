# Introduction
These instructions are for installing Cube on a local machine.  If you just want to try out the application for yourself, this is the easiest way to get started.

# Download & Install PostgreSQL
[Download Page](https://www.postgresql.org/download/)
Make sure you remember what you set as the admin login/password.
Make sure you also install PgAdmin (there's an option in the install process).

# Configure PostGIS
1. open PgAdmin
2. In PgAdmin, create a new database.  Call it "cube_demo".
3. Right click on the database, click "Query Tool..."
4. Paste, "CREATE EXTENSION postgis;" in the query editor and run it (click on the lightning bolt).

# Download & Install Node
[Download Page (use the LTS version)](https://nodejs.org/en/)

# Download & Install Git
[Home/Download Page](https://git-scm.com/)

# Download & Install Microsoft Visual Studio Code
[Download Page](https://code.visualstudio.com/Download)

# Install the Cube API
1. Open the Node.js command prompt (from the start menu)
2. Navigate to the folder you want to install the API
3. Type, "git clone https://github.com/detis46901/API.git"
4. Once it's complete, type, "cd API".
5. Type, "npm install".  This downloads all the dependencies.
6. Open Visual Studio Code.
7. Open the API folder.
8. Open the 'server/core' folder.  Rename the file 'environment-sample.ts' to 'environment.ts'.  Open 'environment.ts'
9. Set the JWT Secret to whatever you want.
10. Change the "DB_HOST" to "localhost"
11. Change the "DB_NAME" to "cube_demo"
12. Change the "DB_USERNAME" to your PostgreSQL admin username
13. Change the "DB_PASSWORD" to your PostgreSQL admin password
14.  Open the terminal (ctrl + `).  That's a backwards apostrophe.
15.  In the terminal, type, "gulp start-server"
16.  It may error.  If it does, run it up to three more times until it doesn't.  This is due to a bug in the order of the table creation.

# Install the client
1. Go back to the node.js command prompt.
2. Navigate to the folder you want to install the client.
3. Type, "git clone https://github.com/detis46901/Cube.git"
4. Type, "cd Cube".
5. Type, "npm install".
6. Open a new window of Visual Studio Code.
7. Open the Cube folder.
8. In the, "src" folder, open the "environment.ts" file.
9. Modify the "centerLat" and "centerLong" variable to the default center of your map.
10. Leave the "centerZoom" at 13 until you try it out and see if that zoom level makes sense for your default.  You may want to change it later.
11. Supply your Bing Maps Key in the "BingMapsKey" field.  This is for the default base imagery.
12. Press, "ctrl+`" to open the terminal.
13. Type, "ng serve"
14.  Go to your browser and open a window.  Go to: "localhost:4200".  This should give you the login page.
15.  Log in.  The standard username and password is:

Username: administrator@gmail.com
Password: admin

With no layers created, there won't be a map.  Go to the Admin Settings to add users, servers, layers, and permissions.