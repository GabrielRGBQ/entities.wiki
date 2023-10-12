# Bitacora
**26/04/2023**
* Creation of the project.
* A minimal FastAPI app has been created, as well as a few diagrams.
* PostgreSQL has been installed in my machine.

**27/04/2023**
* Database configuration with pgAdmin.
* Connecting to the database from the app (successfully executing get all entities).
* Started writting the schemas.py file for pydantic validation. Not yet in use.
* I leave the tutorial at 5h07'.
* Next up could be to execute the get all entities call using routing.

**28/04/2023**
* I added the functionality to create a new entity by doing an HTTP request.
* Also I started using routing. I created the _routes_ directory and cleaned up the main.py file. Finally, I added tags for the documentation.
* Next up could be to implement all CRUD operations for entities.

**29/04/2023**
* All the remaining CRUD operations have been implemented for the object Entity.
* Merge to develop and push. 
* Create the Users route and the create user operation.
* I stop at 6h06' while working in hashing user passwords.

**01/05/2023**
* Create first version of the login process. Still with a hardcoded fake token. Next up continue with that (7h00')

**03/05/2023**
* Create real access token. 
* Send login information through form instead of in the body of the request.
* Protect the first route (post new entity) so that, now, only it is possible to create a new entity when we have a valid token that needs to be sent in the header of the request like so: "Authentication: Bearer [token]".
* Protect all routes in under /entities and check that the authorization is working for each one of them.
* Create two environments in Postman: DEV and PROD.
* Set login token through a variable in postman.
* Associate entities to users at their creation.
* Users can only edit and delete their own entities.
* Create sqlalchemy relationship so that when an entity objects is retrieved, the user object that owns that entity is embedded as well as a field of the entity in the response.
* Continue from the parameters section.

**04/05/2023**
* Store important values in env variables instead of having them hardcoded.
* Start working with likes (just created a new branch).
* Continue from 10h21'. I'm not quite sure why the handling of the likes is done like that (I mean, the deletion is handled together with the creation in a post request). Maybe I decide to do it differently.

**06/05/2023**
* Finally, I have decided that I will do it alike in the tutorial just in case it gives me problems in the future.
* Allow users to add Likes to entities.
* I am having problems trying to update the get_entities function using the join to display the number of likes. The problem seems to be somehow related to schemas.EntityOut.

**09/06/2023**
* I might have solved the bug. Now it seems to be working. However, I should go over everything related to the schemas.py file and ensure that I understand how all of it is working, and that it matches the way it is explained in the tutorial.
* Yes, I have gone through the code and I believe that I solved the issue. It seems to be that Pydantic was requiring me to use CAPS for the first letter of an attribute.

**18/06/2023**
* I watched the part of the tutorial concerning to Alembic.
* I finished working with the "likes" branch.
* I watched the part of the tutorial concerning to CORS.
* Next time, I should probably implement the Alembic part, also the CORS part, and document in my notes both of them.

**11/09/2023**
* I start working in the Alembic part.
* I did the basic setup, but I didn't delete the tables in postgress in order to create them again through Alembic revisions. That's pending for the next time, as well as disabling the creation fron SQLAlmchemy.

**12/09/2023**
* Alembic has been incorporated into the project. Now, we don't create the database tables automatically with SQLAlchemy when running the app if there are differences with what there exists in the database. Instead, we can use Alembic comands to do this. From now on, when we want to change something in the database, we can write in our SQLAlchemy models and create a revision with Alembic. Then just upgrade with Alembic commands.
* While executing `git add` I'm getting the following warning over Alembic files: "warning: in the working copy of 'alembic.ini', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'alembic/env.py', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'alembic/script.py.mako', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'alembic/versions/d89b63d17cbf_add_entities_likes_and_users_tables.py', LF will be replaced by CRLF the next time Git touches it". Maybe this note will help to troubleshoot something in the future.
* Included the handling of the CORS policy. There are a few new lines in main.py to do this.
* Next up in the tutorial is the introduction to git.

**13/09/2023**
* I was trying to deploy the application with Heroku. But that doesn't seem to be possible any more without providing a credit card. However, the tutorial I am following promises to showcase another method of deployment, so I move forward.
* I start with the second deployment method which is using Ubuntu. Last thing I did was to establish an ssh connection with my Ubuntu machine running in Virtual Box.

**14/09/2023**
* Installation of viertualenv and postgress in Ubuntu. In order to login in postgres, we can use sudo -u postgres psql. I change the password for postgres to Pucela.23.
* Later on, we'll need to connect to postgres database not from local host, this is, from our ubuntu machine (or a ssh connection to our ubuntu machine), but directly from our Windows machine. To do that we need to modify a file in /etc/postgresql/14/main. So in postgres.conf we add the line listen_address = "*". This is not a good security practice but I believe that is convinient for us now. Also a few lines must be edited in pg_hba.conf in order to remove the peer authentication and to allow logins from different IPs. Review the tutorial to spot the changes.
* Now, we will try to connect to postgres in Ubuntu from pgadmin in Windows. I don't think I'm being able to do so. I believe that I am connecting to my database in Windows instead the one in Ubuntu due to the port 5432. Check that later. I can also try to reset the peer authentication. If too much time is spent on this, just skip the deployment section and continue the tutorial.

**03/10/2023**
* In the tutorial, the guy manages the production database created in Ubuntu from pgAdmin in Windows. I'm not being able to do so, so I will try to install pgAdmin in Ubuntu and manage the production database from there.
* I installed pgAdmin and created a new server called fatapi-prod. It comes with the one database that is present by default, postgres. At this point I'm not sure whether all of this is going to work, but I continue with the tutorial by creating in my home directory a new directory, called app, for the application.
* I create a virtual environment inside the app directory by executing `virtualenv venv`. In order to activate I execute `source venv/bin/activate`. 
* Inside the app directory, I create a new src directory where I am going to copy the code from github by using `git clone` command.
* At this point, I can use the requirements.txt file in order to install all the dependencies. There is an issue while doing this. It also happens in the tutorial. We have to install something using the following command `sudo apt install libpq-dev`. After that, use requirements.txt again to install everything. Now it runs smoothly. 
* If we just try to execute the app as it is now, we will find errors due to env variables missing. We solve it creating a .env file in our home directory that gives values to those variables.
* In the server I just created in pgAdmin, I create a new database called fastapi. At this point it is advisable to modify the values of .env variables to differenciate them from those in development. 
* Also, at this point, we don't have any tables in our database. So we use alembic for that. With the virtual environment active, we go to src and execute `alembic upgrade head`.
* Now, from the src directory I launch the app without any issues. I stop the tutorial at 12:46:34.

**04/10/2023**
* I change the network adapter settings of the VM from NAT to bridged so that I can make calls to the app from the host machine. It works fine.
* I create a service under /etc/systemd/system called api.service in order to run the application in the background.
* By running the command `sudo systemctl enable api`, we set the service to automatically start on reboot. At this point, all of this is working fine.
* I install NGINX and try to run it, but I get an error. I execute `sudo /etc/init.d/apache2 stop` because this service was preventing nginx from working. Now it works fine. However, apache keeps showing app when I access the machine's ip from the browser. I believe I should take a series of actions to replace it with nginx. I will skip it by now because I'm afraid of introducing errors. So I will not be using it.
* Continue from 13:25:15, with Docker.

**05/10/2023**
* Instead of Docker, I will continue with testing and leave Docker for later.
* I just created the first sample test. Continue from 14:30:08.

**06/10/2023**
* I just started creating real tests. We encounter the problem of using our development database for the testing.
* I stop for today at 15:36 just after I managed to pass the first test using the testing database.

**08/10/2023**
* I start implementing fixtures. I start by wirting a fixture function that creates the database tables and then deletes it for each test that uses that fixture.
* A fixture that depends on another fixture has been successfully implemented.
* We move everything which is related to the database to a different file in order to declutter our file for testing user related stuff.
* I stop at 15:53.

**09/10/2023**
* Just changed the scope of a fixture following the tutorial, so that I does not execute before each single function test.
* Created first test for login.

**10/10/2023**
* Configure conftest.py.

**11/10/2023**
* Just finished writting all the tests for Entities.
* Finished testing for Likes.
* I just managed to successfully run the first github action. Continue the tutorial from 17:57.

**12/10/2023**
* Continued adding functionality to our github actions for the CI/CD pipeline. I created environmental variables using github secrets so that we do not have to hardcode them.
* Also, I included in the .yaml file the creation of the database and the execution of the tests. For some reason, the execution of the tests is failing. It seems to fail to connect to the testing database that we have supposedly created. It says that it does not exist, so in the first fixture before the first test it produces an error.
* It seems to be that the error was caused by a syntactic or spelling error in my .yaml file. I copied the lines responsible for creating the database from the sample file of the tutorial and then worked.
* Then the tutorial explains how to deploy in Heroku and Ubuntu. I will not implement that since I did not do the Docker part and my Ubuntu machine is in VBox. So at this point, I would say that the application is finished.