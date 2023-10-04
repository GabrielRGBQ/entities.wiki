# Notes

### About starting the application
In order to run the app, execute the following command in the project folder: `uvicorn app.main:app --reload`. In order for the app to listen calls from every address, add the following option to the previous command: `uvicorn --host 0.0.0.0 app.main:app --reload`. We use the following command in our production environment to execute the app in multiple processes: `gunicorn -w 4 -k uvicorn.workers.UvicornWorker app.main:app --bind 0.0.0.0:8000`.
In production, we have configured a service to start the app automatically when the systems starts up. If we wanted to do it manually for whatever reason, we just execute `sudo systemctl start api`. Or if we want to restart, we execute `sudo systemctl restart api`.

### Some clarification about the _postgres_ password
Password superuser in postgres: Pucela.23. Same for pgAdmin GUI. I created a new database server in my local machine: Local Postgres (whose address is localhost), along with a user named **postgres** (1) and same password. I know is confusing. The superuser's name is **postgres** (2) as well. Also the database created by default has the name **postgres** (3). So let's not mess up all of that. Inside the server I just created, there is by default a database named **postgres** (4). I will create another one called **_fastapi_**, whose owner is the user **postgres** (1).