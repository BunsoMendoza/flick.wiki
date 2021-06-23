This is where detailed information about the Model goes. All of the information that the Controller and View developers need to know about goes in here. In addition, all of the details that the Server Administrators would need to know also goes in here.

***

# Technical Architecture
The Model layer is accessed by the Controller via a DAO layer that contains the basic CRUD APIs for the system. During the initial phase of development, a Memory-based DAO will be used. Once development is further along, we will switch to a SQL-based DAO.

We are using the MySQL database engine as our actual back-end.

For the SQL-based DAO, JDBC calls will be used to communicate with the database. The MariaDB JBDC driver will be used. It provides better performance characteristics when used with MySQL running in AWS.

***

# Physical Architecture
Our website will be running inside the Oregon AWS region.

The database will run on an AWS-based server from Amazon's Relational Data Services (RDS) service. It can be scaled up significantly if needed. It can also be backed up automatically. Because they are in the same AWS region, the database will have a very high bandwidth network connection to the server(s) running our Java servlet.

***

# Tools
We will use the AWS web console to create and monitor our database instance(s). We will use the MySQLWorkbench to create and configure the databases running inside of the servers.

We will use AWS' RDS and CloudWatch services to monitor the database's performance over time.

***

# POJOS
Here are the key POJOs we need for our system:

## TopTenList
(List of public methods goes here...)

## Member
(List of public methods goes here...)

***

# Database Tables
Here are the key SQL Tables we need for our system:

## TopTenLists
(List of columns goes here...)

## Members
(List of columns goes here...)

(Optional link to an ER Diagram goes here...)

***

DAO Layer APIs
Here is the DAO API we will use: (List of the public DAO methods goes here...)