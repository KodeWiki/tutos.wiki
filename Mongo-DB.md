### Downloading and installing mongo-db (taken from [this video](https://www.youtube.com/watch?v=nMoscn8-620))

1. Download it from [this link](http://www.mongodb.org/download). Choose a stable release for the desired OS, and download the respective tar file (`.tgz` extension)
2. unzip the newly downloaded file using `tar xvf <tar-file-name>.tgz` command
3. Get into the new generated folder. There is a `bin` folder inside which contains all the desired executables. The executables mostly used are
    1. `mongo` : the shell using we connect to the database
    2. `mongod` : the process which runs the database server  
4. Then run `sudo bash` command to become root. To confirm use command `whomami` which should return `root`.
5. By default mongo-db puts its data into `/data/db` folder. So we will have to create one such folder using `mkdir -p /data/db`
6. Use `chmod 777 /data/db` so that any one can write, read and execute in this directory. Not a good practice in production databases, but fine for development environment.
7. use `exit` command to get out of the bash shell.
8. Add `mongo` and `mongod` into path. Note that the mongod starts the server at `27017`. First start `mongod` so that the server can be started then `mongo`. By default it uses a database called `test`. Just to test if every thing is working correctly
    1. `db.names.insert({‘name’:’Nishant’})`
    2. `db.names.find()` should return the newly inserted record.


***

