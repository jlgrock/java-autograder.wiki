Welcome to the java-autograder wiki!

### To create the database
Using the PostgreSQL that is in [Docker Hub](https://registry.hub.docker.com/_/postgres/), create the database with the following command:

<pre>
docker run --name autograder-postgres -e POSTGRES_PASSWORD=mysecretpassword -p 5432:5432 -d postgres:9.5
</pre>

### To stop the database
<pre>
docker stop autograder-postgres
</pre>

### To restart the database
<pre>
docker start autograder-postgres
</pre>

### To delete the database
<pre>
docker rm autograder-postgres
</pre>

