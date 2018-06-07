## PSL Installation ##

If maven is unable to retrieve the PSL 2.0.0 jar files for whatever reason, maven can manually install the necessary packages using the jar files in the `relational/psl/jars/` directory. Please run the following commands from within the `relational/psl/jars/` directory to install the PSL packages.

* `mvn install:install-file -DgroupId=org.linqs -DartifactId=psl-core -Dversion=2.0.0 -Dfile=psl-core-2.0.0.jar -DgeneratePom=true -Dpackaging=jar`
* `mvn install:install-file -DgroupId=org.linqs -DartifactId=psl-groovy -Dversion=2.0.0 -Dfile=psl-groovy-2.0.0.jar -DgeneratePom=true -Dpackaging=jar`
* `mvn install:install-file -DgroupId=org.linqs -DartifactId=psl-parser -Dversion=2.0.0 -Dfile=psl-parser-2.0.0.jar -DgeneratePom=true -Dpackaging=jar`
* `mvn install:install-file -DgroupId=org.linqs -DartifactId=psl-evaluation -Dversion=1.0.0 -Dfile=psl-evaluation-1.0.0.jar -DgeneratePom=true -Dpackaging=jar`
* `mvn install:install-file -DgroupId=org.linqs -DartifactId=psl-dataloading -Dversion=1.0.0 -Dfile=psl-dataloading-1.0.0.jar -DgeneratePom=true -Dpackaging=jar`

## Libra Installation ##

Download and install the latest version of [Libra](http://libra.cs.uoregon.edu/).

## Tuffy Installation ##

To get Tuffy up and running, follow the steps below:

1. Download the `tuffy.jar` file from the [Tuffy homepage](http://i.stanford.edu/hazy/tuffy/doc/). Place the file in the `relational/tuffy/` directory.
2. Download PostgreSQL version 8.4 or later from the [PostgreSQL homepage](https://www.postgresql.org/
). Follow install instructions below.
3. Fill in the `tuffy.conf` file with the necessary missing information.


### PostgreSQL Installation Info

Steps to setup a cluster instance and database within that instance.

1. `initdb <instance>`:
Creates a postgresql cluster! Create one if there isn't one already in `/usr/local/pgsql`

2. `pg_ctl -D /usr/local/pgsql/data -l /usr/local/pgsql/data/logfile start`:
Starts the cluster instance server.

3. `createdb <name>`:
Creates a db once the instance has been started.

You should now be able to connect to the created database.

Helpful tools and commands:

* *pg_ctl*: Helper tool for starting and stopping cluster instances. Does Postmaster tasks.

* *psql*: Helper tool for running sql commands for databases inside the running instance.

* `psql <db>`: Starts a CLI with the current instance and connects to the database. Using the CLI, you can create users, databases, alter roles, etc.

* `ps aux | grep postgres`: Useful for finding out if an instance is already running.