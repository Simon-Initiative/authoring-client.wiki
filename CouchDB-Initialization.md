# CouchDB Initialization

This document describes the steps required to initialize a new CouchDB instance in preparation for course-editor development.

## Prerequisites

* Git clone the course-editor project.

## Steps

1. From within your `course-editor/couch` directory, run CouchDB inside a docker container:

    ```
    $ docker run -p 5984:5984 -v $(pwd)/data:/opt/couchdb/data klaemo/couchdb
    ```

2. After a couple of seconds, open a web browser to [CouchDB web console](http://localhost:5984/_utils)

3. Click the "Setup" option from the left-hand column navigator, and then click "Configure Single Node".

4. In the dialog that appears, enter the Admin credentials of username `su` and password `su` and then click "Configure Node".

5. Then click the "Configuration" option from the left-hand column navigator.

6. A "Config" list will appear, click "CORS".

7. Click the "Enable CORS" button that appears and then select the "All domains (*)" radio button

8. Back in your terminal from the `course-editor/src/data` directory execute the following script to create the database, users, a sample course and necessary meta documents. 

    ```
    $ node couch.js
    ```

9. Shut down the running docker image either by Ctrl-Cing in the terminal where you started it or by using `docker stop container-name` where `container-name` is the name of the container (which can be obtained by running `docker ps`).

10. Finally at the root directory of the `course-editor`, run both CouchDB and the front end via:

    ```
    $ docker-compose up --build
    ```

You will now be in a state where you can freely start and stop services via `docker-compose up` and `docker-compose down` and the settings and data in the CouchDB will remain persisted. 
