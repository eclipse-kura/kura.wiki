This page provides examples covering how to access data contained in a H2 server instance managed by Kura from external applications such as Libreoffice and Python scripts.

### Create a test database instance

The first step involves creating a test database instance and filling it with some data:

1. Create a new database instance named `TestDb` with the following settings:

  * **db.connector.url**: `jdbc:h2:mem:testdb`
  * **password**: `password`
  > For more information about creating a database instance please refer to the **H2 Database: Features and Usage** Wiki page.

2. Insert some data in the database, this can be
easily done using Kura Wires:

  1. Create a Wire Graph as follows:

  ![Wire Graph](https://s3-us-west-2.amazonaws.com/kura-repo/kura-github-wiki-images/h2-examples/wire_graph.png)

  **Timer** is a `Timer` component with default settings

  **Store** is a `DB Store`component configured to use the DB instance previously created by setting the following property:

   * **db.service.pid**: `TestDb`

The Timer component will periodically emit a wire envelope containing a property named `TIMER` whose value is the current timestamp. The store component will create a column with the same name in the `WR_data` table of the database containing the received timestamps.

3. Start the H2 server

Create a new `H2DbServer` instance and configure it to start in TCP mode as follows:

  * **db.server.enabled** : `true`
  * **db.server.type** : `TCP`
  * **db.server.commandline** : `-tcpPort 9123 -tcpAllowOthers -ifExists`

### Accessing the data

An external application can connect to the H2 server in two ways:

 * Using the H2 JDBC Driver

  If the server is configured in TCP mode it exposes the data using a H2 specific protocol implemented by the H2 JDBC driver. In order to use this access mode the H2 jar must be available to the external application since it contains the JDBC driver.

 * Using the Postgresql network protocol

  H2 server also provides an experimental implementation of the Postgresql network protocol (see http://www.h2database.com/html/advanced.html#odbc_driver). This protocol can be enabled by configuring the server in PG mode. This mode should allow any application that supports the Postgresql network protocol to access the database.

#### Access the data using Libreoffice

The H2 JDBC Driver can be used to access database data using Libreoffice. The steps below have been tested using Libreoffice 5.3.3.2 on OSX.

1. Import the H2 jar into Libreoffice classpath

   1. Download H2 jar 1.4.192 from Maven (https://mvnrepository.com/artifact/com.h2database/h2/1.4.192)

   2. Open Libreoffice (any application) and open the preferences window.

   3. Select **Advanced** from the side menu under **LibreOffice** and press the **Class Path** button, the following window should appear:
  ![Libreoffice Classpath](https://s3-us-west-2.amazonaws.com/kura-repo/kura-github-wiki-images/h2-examples/libreoffice_classpath.png)

   4. Click on the **Add Archive** button, select the h2 jar previously downloaded and press **Ok**

   5. Exit from Libreoffice.

> Libreoffice needs a restart to update its classpath. It is important to make sure that the Libreoffice process is terminated before proceeding with the next steps.
 
2. Connect to the database instance

   1. Open Libreoffice Base, the following wizard should appear
    ![Base](https://s3-us-west-2.amazonaws.com/kura-repo/kura-github-wiki-images/h2-examples/base.png)

    Select **Connect to and existing database** and click next

   2. Set the JDBC driver and DB URL as follows
    ![JDBC](https://s3-us-west-2.amazonaws.com/kura-repo/kura-github-wiki-images/h2-examples/base_url.png)

    * **Datasource URL** : `jdbc:h2:tcp:<ip-address>:9123/mem:testdb`
      Replacing `<ip-address>` with the address of the device running Kura.

    * **JDBC Driver**: `org.h2.Driver`

       Click on **Test Class** to make sure that the driver can be loaded successfully.

   3. Set the credentials
    ![Credentials](https://s3-us-west-2.amazonaws.com/kura-repo/kura-github-wiki-images/h2-examples/user_name.png)

    Enter `SA` in the user name field, check the **Password required** filed and click **Test connection**, enter `password` in the **Password** field when required.

      > Make sure that the port 9123 is open on the device firewall before connecting.

    Click **Next**.

    Leave the settings unchanged on the next screen, press **Finish** and save the database.

   4. View database contents

     After the previous steps you should see the following screen
     ![Main](https://s3-us-west-2.amazonaws.com/kura-repo/kura-github-wiki-images/h2-examples/base_main.png)

     Double click on the `WR_data` table, its contents should be displayed

     ![Query result](https://s3-us-west-2.amazonaws.com/kura-repo/kura-github-wiki-images/h2-examples/query_result.png)

 At this point Libreoffice should have created a Datasource representing the database, it can be used for importing data from the database to other Libreoffice applications, like Calc.

3. Importing the data in Calc

    1. Open Calc, click on **View** > **Data sources**
    ![Data Sources](https://s3-us-west-2.amazonaws.com/kura-repo/kura-github-wiki-images/h2-examples/data_sources.png)
    And entry with the same name as the database file previously saved (in this case `test`) should be visible in the top left part of the screen, it should be possible to expand it and find the `TESTDB.PUBLIC.WR_data` table under **Tables**.

    2. The data from the table can be imported in Calc by dragging and dropping the `TESTDB.PUBLIC.WR_data` table in an empty cell of the spreadsheet.
    ![Imported data](https://s3-us-west-2.amazonaws.com/kura-repo/kura-github-wiki-images/h2-examples/imported_data.png)
    
#### Access the data using Python

This section describes how to access the data previously cerated using two different Python libraries. It will be assumed that the scripts are created and executed on a Raspberry PI running Raspbian and that the Kura instance hosting the database is running on the same machine.

##### JayDeBeApi

The JayDeBeApi library allows to use JDBC drivers from Python. In order to use this library the H2 jar is required, since it contains the 
needed JDBC driver.

1. Install the `pip` tool:

  ```bash
  sudo apt-get install python3-pip
  ```

2. Install the `jaydebeapi` module using pip:

  ```bash
  sudo pip3 install jaydebeapi
  ```

3. Download the H2 jar from Maven Central

  ```bash
  curl "http://central.maven.org/maven2/com/h2database/h2/1.4.192/h2-1.4.192.jar" > h2.jar
  ```

3. Create and run the following Python 3 script from the same directory as the H2 jar:

  ```python
  import jaydebeapi
  conn = jaydebeapi.connect("org.h2.Driver", # driver class
                             "jdbc:h2:tcp:localhost:9123/mem:testdb", # JDBC url
                             ["SA", "password"], # credentials
                             "./h2.jar",) # location of H2 jar
  try:
          curs = conn.cursor()
          # Fetch the last 10 timestamps
          curs.execute("SELECT TIMER FROM \"WR_data\" ORDER BY TIMER DESC LIMIT 10")
          for value in curs.fetchall():
                  # the values are returned as wrapped java.lang.Long instances
                  # invoke the toString() method to print them
                  print(value[0].toString())
  finally:
          if curs is not None:
                  curs.close()
          if conn is not None:
                  conn.close()
  ```

  It should print on the console the latest 10 timestamp values generated by the Timer component.

##### psycopg2

The `psycopg2` Python module allows to connect to the server in Postgresql mode.

1. Change the H2 Server mode to Postgres:

  * **db.server.enabled** : `true`
  * **db.server.type** : `PG`
  * **db.server.commandline** : `-pgPort 9123 -pgAllowOthers -ifExists

2. Install the `pip` tool as in the previous section

3. Install `postgresql-server-dev-9.4` package:

  ```bash
  sudo apt-get install postgresql-server-dev-9.4
  ```

4. Install the `psycopg2` module using pip:

  ```bash
  sudo pip3 install psycopg2
  ```

5. Create and run the following Python 3 script:

  ```python
  import psycopg2
  conn = psycopg2.connect("dbname=mem:testdb user=sa password=password host=localhost port=9123")
  try:
          curs = conn.cursor()
          # Fetch the last 10 timestamps
          curs.execute("SELECT TIMER FROM \"WR_data\" ORDER BY TIMER DESC LIMIT 10")
          print(curs.fetchall())
  finally:
          if curs is not None:
                  curs.close()
          if conn is not None:
                  conn.close()
  ```

  It should print on the console the latest 10 timestamp values generated by the Timer component like the previous script.
