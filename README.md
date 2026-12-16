# README

## Introduction

This Docker build creates older versions of Grouper, which were released before Grouper was distributed as an OCI image. Why would you want this? The most likely reason would be
that you are currently on an older Grouper version, and want to set up a simulation of your install to test upgrade paths. These images are also useful for historical references. As time
and technology moves forward, it will become more difficult to set up these versions without workarounds. For example, the 2.2.x installers used Tomcat 6, which is no
longer compatible with newer versions of Java 8. This 2.3.0 build uses the Tomcat 8.5.12 that the Grouper 2.3.0 installer expects.

The original standalone installer jar would download a number of distribution files for Tomcat, TomEE, Ant, Grouper artifacts, and patch bundles. All 2.3.0 API, UI, and PSPNG patches are installed.
To save time in building, and in case the original sources become unavailable, these files have all been downloaded and mounted in a build container, so the installer can do an offline build.

This image uses Amazon Corretto Java 8, similar to official Grouper images. There was no compelling reason for that other than to match standard Grouper, and openjdk would have also worked.

In its current form, it doesn't use a build container. It does clean up the unpacked distro files, but there could be other extraneous files included in the image. It also keeps the installed directory names in their default locations; e.g. /opt/grouper.apiBinary-2.3.0 or /opt/grouper.ui-2.3.0. Depending on the customer, this may match more closely with their installation, compared to a cleaner image with the runtime directories renamed and organized.

## Version

This branch builds:

- Base version: 2.3.0
- API patch level: 110 (patches 0-110)
- UI patch level: 47 (patches 0-47)
- WS patch level: 13 (patches 0-13)
- PSPNG patch level: 24 (patches 0-24)

## Building an image

```
docker build -t grouper-legacy:2.3.0 .
```

## Starting a container

### Configuring Grouper properties

- grouper.hibernate.properties: Set the hibernate.connection url, username, and password values.
- morphString.properties: Only needed if you keep encrypted passwords in other properties files; no need to modify otherwise
- sources.xml: Grouper 2.3.0 still reads subject sources from sources.xml (its default location is `classpath:sources.xml`, set by `subject.sources.xml.location` in subject.properties). The format is not well documented in the Grouper wiki, but `sources.example.xml` in the API conf directory has LDAP and other examples.

You can mount all these directly to `/opt/grouper.ui-${VERSION}/dist/grouper/WEB-INF/classes/`.


### Initializing an external database

This requires you have an external database that the Grouper container is able to connect to. Before running the UI/WS container, run the container with the `initdb` command, which will run `bin/gsh.sh -registry -runscript -noprompt` (which sets up the database) and exit. Alternatively,
set environment variable GROUPER_INITDB=y, which will also run the gsh initialization, then afterward run any container command (or the UI/WS if none passed).


### Running the quickstart database

The image includes an embedded HSQL database, already initialized with the Grouper data, and sample data added in. To start it before running another command, run the container with environment option `GROUPER_STARTQS=y`. Since the default grouper.hibernate.properties file is already set up to access this database, nothing more needs to be configured. For example, the command below will start the quickstart database, then run the UI/WS.

```
docker run --rm -p 9001:9001 -p 8080:8080 -e GROUPER_STARTQS=y grouper-legacy:2.3.0
```

### Running UI/WS

This is the default image command, so just start up a new container (with custom property files mounted). This is configured to run both /grouper and /grouper-ws contexts.

If using the built-in quickstart database, you may want to open port 9001:9001 if you need database access.

If you want to remote debug, add environment `CATALINA_OPTS=-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=5005`, and port mapping `-p 8000:5005`.

The default access to the UI and WS is using Basic Authentication, with login GrouperSystem/GrouperSystem. This is set by the Grouper installer in Tomcat's `conf/tomcat-users.xml` (installer properties `grouperInstaller.autorun.setGrouperSystemPasswordInTomcatUsers` and `grouperInstaller.autorun.grouperSystemPassword`, in `files/install/grouper.installer.properties`).


## Notes for workarounds

- The postgres jdbc jar included with 2.3.0 (postgresql-9.3-1101.jdbc3, in `lib/jdbcSamples`) does not work with recent Postgres versions. If using postgres, mount a current version to /opt/grouper.ui-${VERSION}/dist/grouper/WEB-INF/lib/postgresql.jar.

- The installer property `grouperInstaller.autorun.wrongJavaContinue` is set to true, so the installer continues even if it doesn't like the Java version (Corretto 8 here).

- The installer also installs TomEE 7.0.0 for the `/grouper-ws-scim` context, but the default image command only starts Tomcat, so SCIM is not served by default.



## NOTES


### importing quickstart data manually

Users:

```
gsh -registry -runsqlfile /opt/subjects.sql -noprompt
```

Groups:

```
gsh -xmlimportold GrouperSystem /opt/quickstart.xml -noprompt
```


### where are the files?

UI webapp base is /opt/grouper.ui-2.3.0/dist/grouper

WS webapp is /opt/grouper.ws-2.3.0/grouper-ws/build/dist/grouper-ws

Tomcat config is in /opt/apache-tomcat-8.5.12/conf/server.xml (which defines the /grouper and /grouper-ws contexts)

Tomcat logs are in /opt/apache-tomcat-8.5.12/logs

Grouper logs from gsh will be in /opt/grouper.apiBinary-2.3.0/logs/grouper_error.log

Grouper logs from UI will be in /var/log/grouper/grouper_error.log
