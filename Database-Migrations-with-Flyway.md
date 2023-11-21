
#### Flyway by Redgate

Flyway is an open-source database-migration tool.

> There are 2 approaches when it comes to a database build:

 * **Full build from scratch** [`flyway:clean`, `flyway:migrate`] – spin up a new, empty database or clean a database dedicated for builds and then apply all the migration scripts to take it from 0 to the latest version  
 * **Incremental builds** [`flyway:migrate`] – have an existing database dedicated for builds.  _Do not clean it.  Just run flyway migrate to apply the new migration_ scripts

> Schema creation

By default, Flyway will attempt to create the schemas provided by the schemas and defaultSchema configuration options. This behavior can be toggled with the createSchemas configuration option.

This might be useful when you want complete control over how schemas are created.

> The createSchemas option and the Schema History Table

Flyway requires a schema for the schema history table to reside in before running a migration. When createSchemas is false, it will be impossible for the schema history table to be created, unless a schema already exists for it to reside in.

So, given a configuration like this:

```properties
flyway.createSchemas=false
flyway.schemas=my_schema
```

Legacy CONF format
```properties
flyway.createSchemas=true
flyway.initSql=CREATE IF NOT EXISTS flyway_history_schema
flyway.schemas=flyway_history_schema,my_schema

flyway.url=jdbc:mysql://localhost:3306/
flyway.user=root
flyway.password=root

flyway.locations=filesystem:resources/db/migration


# Whether placeholders should be replaced. (default: true)  Ex:${user}
# flyway.placeholderReplacement=
# Placeholders to replace in SQL migrations.
# flyway.placeholders.user=
# flyway.placeholders.keyABC=valueXYZ
flyway.placeholderReplacement=false
```

The following can happen if createSchemas is true:

 * Run migrate
 * my_schema is created by Flyway
 * initSql is executed, so flyway_history_schema is created
 * Because **flyway_history_schema** is the default schema, Flyway attempts to create the schema history table in flyway_history_schema

```
+-----------+---------+------------------------------+----------+---------+
| Category  | Version | Description                  | Type     | State   |
+-----------+---------+------------------------------+----------+---------+
| NULL      | NULL    | << Flyway Schema Creation >> | SCHEMA   | Success |
| NULL      | NULL    | << Flyway Baseline >>        | BASELINE | Success | (Created before Versioned and removed)
| Versioned | 1.1.1   | Initial Build                | SQL      | Success |
| Versioned | 1.1.2   | Pubs Original Data           | SQL      | Success |
+-----------+---------+------------------------------+----------+---------+
```

maven log

```
---------------------------------------------------applied 1 migration to schema [V1__initialSchema.sql]
Database: jdbc:mysql://localhost:3306/ (MySQL 8.0)
[INFO] Creating schema `my_schema` ...
[INFO] Creating Schema History table `my_schema`.`flyway_schema_history` ...
[INFO] Current version of schema `my_schema`: null
[INFO] Migrating schema `my_schema` to version "1 - my_schemabaseschemadata"
[INFO] Successfully applied 1 migration to schema `my_schema`, now at version v1 (execution time 00:03.309s)
[INFO] Flyway Community Edition 8.5.13 by Redgate
[INFO] See what's new here: https://flywaydb.org/documentation/learnmore/releaseNotes#8.5.13

---------------------------------------------------No migration necessary - validated 2 migrations [my_schema, V1__initialSchema.sql]
[INFO] Database: jdbc:mysql://localhost:3306/ (MySQL 8.0)
[INFO] Successfully validated 2 migrations (execution time 00:00.117s)
[INFO] Current version of schema `my_schema`: 1
[INFO] Schema `my_schema` is up to date. No migration necessary.
[INFO] Flyway Community Edition 8.5.13 by Redgate
[INFO] See what's new here: https://flywaydb.org/documentation/learnmore/releaseNotes#8.5.13
```

#### [Flyway Naming Patterns](https://www.red-gate.com/blog/database-devops/flyway-naming-patterns-matter)

The default naming patterns within Flyway are [documented clearly](https://flywaydb.org/documentation/migrations#naming). You have a prefix that determines the type of file, whether a `versioned migration` (**V**), an `undo migration` (**U**), or a `repeatable migration` (**R**). That goes at the front of the file name. Next, you have a version number. This can be almost any format that you like, but it has to be unique for any given migration (although a versioned migration and an undo migration must share a common version number) and it has to be logically ordered. Then, you add two underscores, in order to separate the functional naming aspects of the file from the purely descriptive. After that, it’s just text. You can use an underscore between words and it will be translated as spaces. There’s even a neat graphic describing this:

<img src="https://www.red-gate.com/wp-content/uploads/2020/07/flyway_naming.png" alt="" width="873" height="167">

See [configuration](https://documentation.red-gate.com/fd/flyway-cli-and-api/configuration/parameters) for a full list of supported configuration parameters.

```properties
# File name prefix for versioned SQL migrations (default: V)
# Versioned SQL migrations have the following file name structure: prefixVERSIONseparatorDESCRIPTIONsuffix,
# which using the defaults translates to V1_1__My_description.sql
# flyway.sqlMigrationPrefix=

# The file name prefix for undo SQL migrations. (default: U)
# Undo SQL migrations are responsible for undoing the effects of the versioned migration with the same version.
# They have the following file name structure: prefixVERSIONseparatorDESCRIPTIONsuffix,
# which using the defaults translates to U1.1__My_description.sql
# Flyway Teams only
# flyway.undoSqlMigrationPrefix=

# File name prefix for repeatable SQL migrations (default: R)
# Repeatable SQL migrations have the following file name structure: prefixSeparatorDESCRIPTIONsuffix,
# which using the defaults translates to R__My_description.sql
# flyway.repeatableSqlMigrationPrefix=

# File name separator for Sql migrations (default: __)
# SQL migrations have the following file name structure: prefixVERSIONseparatorDESCRIPTIONsuffix,
# which using the defaults translates to V1_1__My_description.sql
# flyway.sqlMigrationSeparator=

# Comma-separated list of file name suffixes for SQL migrations. (default: .sql)
# SQL migrations have the following file name structure: prefixVERSIONseparatorDESCRIPTIONsuffix,
# which using the defaults translates to V1_1__My_description.sql
# Multiple suffixes (like .sql,.pkg,.pkb) can be specified for easier compatibility with other tools such as
# editors with specific file associations.
# flyway.sqlMigrationSuffixes=


# Allows migrations to be run "out of order" (default: false).
# If you already have versions 1 and 3 applied, and now a version 2 is found,
# it will be applied too instead of being ignored.
# flyway.outOfOrder=
```

Flyway is an open-source database migration tool. It strongly favors simplicity and convention over configuration.

It is based around just 7 basic commands: [Migrate](https://documentation.red-gate.com/fd/flyway-cli-and-api/commands/migrate), [Clean](https://documentation.red-gate.com/fd/flyway-cli-and-api/commands/clean), [Info](https://documentation.red-gate.com/fd/flyway-cli-and-api/commands/info), [Validate](https://documentation.red-gate.com/fd/flyway-cli-and-api/commands/validate), [Undo](https://documentation.red-gate.com/fd/flyway-cli-and-api/commands/undo), [Baseline](https://documentation.red-gate.com/fd/flyway-cli-and-api/commands/baseline) and [Repair](https://documentation.red-gate.com/fd/flyway-cli-and-api/commands/repair).

| Commands | Images |
| :-- | :--: |
| **Baseline**<br/>Baselines an existing database, excluding all migrations up to and including baselineVersion.<br/>Baseline is for introducing Flyway to [existing databases](https://documentation.red-gate.com/fd/flyway-cli-and-api/learn-more/existing-database-setup) by baselining them at a specific version. This will cause [Migrate](https://documentation.red-gate.com/fd/flyway-cli-and-api/commands/migrate) to ignore all migrations up to and including the baseline version. Newer migrations will then be applied as usual. | ![](https://documentation.red-gate.com/fd/files/183306238/183306326/1/1668097718502/command-baseline.png) |
| **Clean**<br/>Drops all objects in the configured schemas.<br/>Clean is a great help in development and test. It will effectively give you a fresh start, by wiping your configured schemas completely clean. All objects (tables, views, procedures, ...) will be dropped.<br/>**Needless to say: do not use against your production DB!** | ![](https://documentation.red-gate.com/fd/files/183306238/183306327/1/1668097718829/command-clean.png) |
| **Info**<br/>Prints the details and status information about all the migrations.<br/>Info lets you know where you stand. At a glance you will see which migrations have already been applied, which other ones are still pending, when they were executed and whether they were successful or not. | ![](https://documentation.red-gate.com/fd/files/183306238/183306324/1/1668097717804/command-info.png) |
| **Migrate**<br/>Migrates the schema to the latest version. Flyway will create the schema history table automatically if it doesn't exist. | ![]() |
| **Repair**<br/>Repairs the schema history table. | ![](https://documentation.red-gate.com/fd/files/183306238/183306322/1/1668097716989/command-repair.png) |
| **Undo**<br/>Undoes the most recently applied versioned migration. | <img alt="Undo" src="https://documentation.red-gate.com/fd/files/183306238/183306323/1/1668097717422/command-undo.png"> |
| **Validate**<br/>Validates the applied migrations against the available ones. | ![](https://documentation.red-gate.com/fd/files/183306238/183306320/1/1668097716264/command-validate.png) |



#### Migrate

Migrate is the centerpiece of the Flyway workflow. It will scan the filesystem or your classpath for available migrations. It will compare them to the migrations that have been applied to the database. If any difference is found, it will migrate the database to close the gap.

Migrate should preferably be executed on application startup to avoid any incompatibilities between the database and the expectations of the code.


_**Behavior**_
Executing migrate is idempotent and can be done safely regardless of the current version of the schema.

_Example 1_: We have migrations available up to version 9, and the database is at version 5.<br/>
_Migrate will apply the migrations 6, 7, 8 and 9 in order._

_Example 2_: We have migrations available up to version 9, and the database is at version 9.<br/>
_Migrate does nothing._


#### Repair

Repair is your tool to fix issues with the schema history table. It has a few main uses:

 * Remove failed migration entries (only for databases that do NOT support DDL transactions)
 * Realign the checksums, descriptions, and types of the applied migrations with the ones of the available migrations
 * Mark all missing migrations as deleted

As a result, repair must be given the same [locations](https://documentation.red-gate.com/fd/flyway-cli-and-api/configuration/parameters/flyway/locations) as migrate!

#### Undo Migrations

API/Maven/Gradle users will need to include flyway-proprietary as a dependency in order to use undo. For example:
```xml
<dependency>
    <groupId>com.redgate.flyway</groupId>
    <artifactId>flyway-proprietary</artifactId>
    <version>10.0.1</version>
</dependency>
```

Use the [Undo](https://flywaydb.org/documentation/command/undo) command to rollback migrations. Try Flyway Teams for 28 day free trial by sign up.

> `org.flywaydb.core.api.FlywayException`

```
 * Unable to parse statement ... No value provided for placeholder: ${lastName}

SpringBoot: spring.flyway.placeholderReplacement=false
     Maven: -Dflyway.placeholderReplacement=false
```
> MySQL [Limits on Table Column Count and Row Size](https://dev.mysql.com/doc/refman/5.7/en/column-count-limit.html)  [InnoDB Limits](https://dev.mysql.com/doc/refman/5.7/en/innodb-limits.html)

```
 * #1118 - Caused by: java.sql.SQLSyntaxErrorException: Row size too large. 
The maximum row size for the used table type, not counting BLOBs, is 65535.  This includes storage overhead, check the manual.
You have to change some columns to TEXT or BLOBs


SELECT @@innodb_default_row_format;
-- SET GLOBAL innodb_default_row_format=COMPACT;
SET GLOBAL innodb_default_row_format=dynamic; -- Message    : Index column size too large. The maximum column size is 767 bytes.


 * 

SELECT @@innodb_strict_mode;
SET GLOBAL innodb_strict_mode=0;

 * DB Table Columns Character set: 'utf8mb3' is deprecated and will be removed in a future release. 
Please use utf8mb4 instead (SQL State: HY000 - Error Code: 1287)

SOL: SET character_set_client = utf8mb4;

```


#### [Flyway Maven plugin](https://documentation.red-gate.com/fd/maven-goal-184127408.html)

Open Source Edition - pom.xml

```xml
<build>
    ...
<plugin>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-maven-plugin</artifactId>
    <version>8.5.13</version> <!-- 10.0.1 -->
    
    <dependencies>
        <!-- Flyway -->
        <dependency>
            <groupId>org.flywaydb</groupId>
            <artifactId>flyway-core</artifactId>
            <version>8.0.5</version>
        </dependency>
        <dependency>
            <groupId>mysql</groupId>
            <artifactId>mysql-connector-java</artifactId>
            <version>8.0.28</version>
        </dependency>
    </dependencies>
</plugin>
    ...
</build>
```

Flyway Community Edition - `pom.xml`

```xml
<pluginRepositories>
    ...
    <pluginRepository>
        <id>redgate</id>
        <url>https://download.red-gate.com/maven/release</url>
    </pluginRepository>
    ...
</pluginRepositories>
<build>
    ...
    <plugin>
        <groupId>com.redgate.flyway</groupId>
        <artifactId>flyway-maven-plugin</artifactId>
        <version>10.0.1</version>
    </plugin>
    ...
</build>
```

```properties
# Your Flyway license key (FL01...). Not yet a Flyway Teams/Enterprise Edition customer?
# To try out the extended features in Flyway for 30 days, request your Flyway trial license key at:
# Teams - https://www.red-gate.com/products/flyway/teams/trial/
# Enterprise - https://www.red-gate.com/products/flyway/enterprise/trial/
# Flyway Teams/Enterprise only
# flyway.licenseKey=

# The destination for the Flyway report
# Defaults to the current directory and base filename of 'report':
# flyway.reportFilename
```

> NOTE: By downloading Flyway Teams/Enterprise Maven Plugin you confirm that you have read and agree to the terms of the [Redgate EULA](https://www.red-gate.com/assets/purchase/assets/subscription-license.pdf?_ga=2.265045707.556964523.1656332792-1685764737.1620948215).

> `Maven Runconfiguration`

|  |  |
| :-- | :-- |
| Name | `Flyway Migrate` |
| Base Directory | `${workspace_loc:/MyApp}` |
| Goals | `--non-recursive`<br/>` -Dflyway.url=jdbc:mysql://${env.FLYWAY_HOST}:3306/`<br/>` -Dflyway.configFiles=resources/config/local/myFlywayConfig.conf`<br/>` flyway:migrate` |

> we create `myFlywayConfig.conf` in `$PROJECT_ROOT` with the following content:
```properties
#flyway.url=jdbc:mysql://localhost:3306/
flyway.user=root
flyway.password=root
flyway.createSchemas=true
flyway.schemas=app-db
flyway.locations=filesystem:resources/db/migration
flyway.placeholderReplacement=false
```
The application database schema is **app-db**.

> Define First Migration <sup>[baeldung.com](https://www.baeldung.com/database-migrations-with-flyway)</sup>

Flyway adheres to the following naming convention for migration scripts:

**`<Prefix><Version>__<Description>.sql`** 

Ex: V1_1_0__my_first_migration.sql
```sql
CREATE TABLE IF NOT EXISTS `employee` (

    `id` int NOT NULL AUTO_INCREMENT PRIMARY KEY,
    `name` varchar(20),
    `email` varchar(50),
    `date_of_birth` timestamp

)ENGINE=InnoDB DEFAULT CHARSET=UTF8;
```

> Execute Migrations
```cmd
$ mvn clean flyway:migrate -Dflyway.configFiles=myFlywayConfig.conf
```

> Define and Execute Second Migration `V2_0_create_department_schema.sql`

```sql
CREATE TABLE IF NOT EXISTS `department` (

`id` int NOT NULL AUTO_INCREMENT PRIMARY KEY,
`name` varchar(20)

)ENGINE=InnoDB DEFAULT CHARSET=UTF8; 

ALTER TABLE `employee` ADD `dept_id` int AFTER `email`;
```

Finally, we can verify that both migrations were indeed successful by invoking the following Maven command:
```cmd
$ mvn flyway:info -Dflyway.configFiles=myFlywayConfig.conf
```

> Run only parent **pom.xml** in maven multi-module project <sup>[ref1](https://stackoverflow.com/questions/4811870/how-to-run-only-parent-pom-xml-in-maven-multi-module-project), [ref2](https://stackoverflow.com/q/1670900/5081877)</sup>

```
mvn --help
...
-N,--non-recursive    Do not recurse into sub-projects
```

**--non-recursive**
```cmd
$ mvn --non-recursive clean flyway:migrate -Dflyway.configFiles=resources/config/local/myFlywayConfig.conf
```

Flyway has the following commands at its disposal:   [Migrate](https://documentation.red-gate.com/fd/migrate-184127460.html) ,   [Clean](https://documentation.red-gate.com/fd/clean-184127458.html) ,   [Info](https://documentation.red-gate.com/fd/info-184127459.html) ,   [Validate](https://documentation.red-gate.com/fd/validate-184127464.html) ,   [Undo](https://documentation.red-gate.com/fd/undo-184127463.html) ,   [Baseline](https://documentation.red-gate.com/fd/baseline-184127456.html), [Repair](https://documentation.red-gate.com/fd/repair-184127461.html), [Check](https://documentation.red-gate.com/fd/check-224919699.html) and [Snapshot](https://documentation.red-gate.com/fd/snapshot-184127462.html) .

<!--StartFragment-->
Name | Description
-- | --
migrate | Migrates the database
clean | Drops all objects in the configured schemas
info | Prints the details and status information about all the migrations
validate | Validates the applied migrations against the ones available on the classpath
undo Flyway Teams | Undoes the most recently applied versioned migration
baseline | Baselines an existing database, excluding all migrations up to and including baselineVersion
repair | Repairs the schema history table

<!--EndFragment-->

> [Configuration Files](https://documentation.red-gate.com/fd/configuration-files-224003079.html)

Flyway supports loading configuration via text files. By default, Flyway will load configuration files from the following locations:

| Load directory | Config Files |
| :-- | :-- |
| `<current-dir>/` | Current directory (`workingDir/flyway.conf`). |
| `<user-home>/`   | User’s home directory (`userhome/flyway.conf`). |
| `<install-dir>/conf/` | Within `flyway.conf` in the `conf` subdirectory of the directory where Flyway was installed (`installDir/conf/flyway.conf`). |

Example configuration file

```properties
# JDBC url to use to connect to the database
# Aurora MySQL      : jdbc:mysql://<instance>.<region>.rds.amazonaws.com:<port>/<database>?<key1>=<value1>&<key2>=<value2>...
flyway.url=jdbc:example:database
# User to use to connect to the database. Flyway will prompt you to enter it if not specified, and if the JDBC
# connection is not using a password-less method of authentication.
flyway.user=root

# Password to use to connect to the database. Flyway will prompt you to enter it if not specified, and if the JDBC
# connection is not using a password-less method of authentication.
flyway.password=root

# The SQL statements to run to initialize a new database connection immediately after opening it. (default: none)
# flyway.initSql=

# Whether Flyway should attempt to create the schemas specified in the flyway.schemas property
# flyway.createSchemas=

# Comma-separated list of the schemas managed by Flyway. These schema names are case-sensitive. If not specified, Flyway uses
# the default schema for the database connection. If flyway.defaultSchema is not specified, then the first of
# this list also acts as the default schema.
# Consequences:
# - Flyway will automatically attempt to create all these schemas, unless they already exist.
# - The schemas will be cleaned in the order of this list.
# - If Flyway created them, the schemas themselves will be dropped when cleaning.
# flyway.schemas=


```

-----

#### [Spring Boot with Flyway](https://docs.spring.io/spring-boot/docs/current/reference/html/howto.html#howto.data-initialization.migration-tool.flyway)

> Run Flyway with Spring Boot <sup>Disabling Flyway in Spring Boot</sup>

Spring Boot auto enable and trigger Flyway at the application startup when you include the Flyway core library into the project. In case you'd like to turn it off, update this setting `spring.flyway.enabled to false` (true is the default value)

```
Spring Boot 1.x
flyway.enabled=false

Spring Boot 2.x and above
spring.flyway.enabled=false
```


> Config Flyway DataSource

Spring Boot uses either annotations or external properties to connect Flyway to the underlying data source

`@Primary DataSource` or `@FlywayDataSource` annotation

`spring.datasource.[url, username, password]`, or `spring.flyway.[url, user, password]` properties

```properties
# Alternatively, you can use Flyway\u2019s native DataSource by setting spring.flyway.[url,user,password] in external properties. : /flyway_demo?useSSL=false
spring.flyway.url=jdbc:mysql://localhost:3306/app_fly?useSSL=false
spring.flyway.user=root
spring.flyway.password=root

## This is important
# Hibernate ddl auto (create, create-drop, validate, update)
spring.jpa.hibernate.ddl-auto = validate
#hibernate.hbm2ddl.auto=validate

# Flyway Configuration - Resource-Folder
#spring.flyway.locations=classpath:db/migration/common,classpath:db/migration/local
spring.flyway.locations=classpath:db/migration
#[org/springframework/boot/autoconfigure/orm/jpa/JpaBaseConfiguration$JpaWebConfiguration.class]: Initialization of bean failed; nested exception is 
#org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'flywayInitializer' defined in class path resource 
#[org/springframework/boot/autoconfigure/flyway/FlywayAutoConfiguration$FlywayConfiguration.class]: Invocation of init method failed; nested exception is #org.flywaydb.core.api.FlywayException: Found non-empty schema(s) `app_fly` but no schema history table. Use baseline() or set baselineOnMigrate to true to initialize the schema history table.
# https://www.red-gate.com/hub/product-learning/flyway/exploring-the-flyway-schema-history-table
spring.flyway.baselineOnMigrate=true

# Caused by: org.flywaydb.core.api.FlywayException: Unable to parse statement in db/migration/V1__basicSchma.sql at line 983 col 1. See https://rd.gt/3ipi7Pm for more information: No value provided for placeholder: ${lastName}.  Check your configuration!
spring.flyway.placeholderReplacement=false

# Flyway failed to initialize: none of the following migration scripts locations could be found:
# 	- classpath:db/migration

#spring.flyway.enabled=true
```

```xml
</dependencyManagement> <!--  Not here as <packaging>pom</packaging> --> </dependencyManagement>

<dependencies>
    <dependency>
        <groupId>org.flywaydb</groupId>
        <artifactId>flyway-core</artifactId>
    </dependency>
    <dependency>
        <groupId>mysql</groupId>
        <artifactId>mysql-connector-java</artifactId>
        <scope>runtime</scope>
    </dependency>
</dependencies>
```


Logs

```
========================================================
o.f.c.internal.license.VersionPrinter    : Flyway Community Edition 8.0.5 by Redgate
Database: jdbc:mysql://localhost:3306/flyway_demo (MySQL 8.0)

Successfully validated 3 migrations (execution time 00:00.042s)

Creating Schema History table `flyway_demo`.`flyway_schema_history` ...
Current version of schema `flyway_demo`: << Empty Schema >>
Migrating schema `flyway_demo` to version "1 - init"
Migrating schema `flyway_demo` to version "1.2 - S16"
Migrating schema `flyway_demo` to version "1.3 - S17"

Successfully applied 3 migrations to schema `flyway_demo`, now at version v1.3 (execution time 00:00.138s)
========================================================
Flyway Community Edition 8.0.5 by Redgate
Database: jdbc:mysql://localhost:3306/flyway_demo (MySQL 8.0)

Successfully validated 4 migrations (execution time 00:00.039s)

Current version of schema `flyway_demo`: 1.3
Migrating schema `flyway_demo` to version "1.4 - S18"

Successfully applied 1 migration to schema `flyway_demo`, now at version v1.4 (execution time 00:00.089s)
========================================================
Flyway Community Edition 8.0.5 by Redgate
Database: jdbc:mysql://localhost:3306/flyway_demo (MySQL 8.0)

Successfully validated 4 migrations (execution time 00:00.082s)
Current version of schema `flyway_demo`: 1.4

Schema `flyway_demo` is up to date. No migration necessary.
========================================================
```

-----


