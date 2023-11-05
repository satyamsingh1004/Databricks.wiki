# Requirement
* As companies started to collect large amounts of data from many different sources, data architects began **envisioning a single system to store data for many different types of usage scenarios**, including analytical products and machine learning (ML) workloads.

# Current Data Management Limitations
* Historically, many different solutions have been created and used to address this need; a database, a data warehouse, and, during the last decade, 
  the data lake concept.

# History
## Database
* In the early days of DM, the **relational database** was the primary method that companies used to collect, store, and analyze data (as the amount 
  of data that needed to be stored was relatively small). But laster as the data volume increased, the companies ended up with dozens of disconnected 
  databases. (decentralized, fragmented stores of data, called data silos)
## Data warehouses
* **Data warehouses** were born to meet this need and to unite disparate databases across the organization.
  Data warehouses only supported BI and reporting use cases, no support for AI/ML. They also lacked scalability and flexibility.Vendor Lock-ins.
## Data lakes
* This started the push for yet another DM solution: **data lakes** that could offer repositories for raw data in a variety of formats.
* Data lake does not support ACID transactions.
### Challenges of data lakes
* Appending data is hard: appending new data into the data lake while also trying to read it causes data consistency issues
* Modification of existing data is difficult
* Combining real-time operations and batch leads to inconsistencies because data lakes don’t support transactions.
* It’s costly to keep historical data versions
* Data lakes perform poorly
* You may have data quality issues

# Lakehouse
* This new architecture merges the best parts from data lakes with the best parts from data warehouses. 
* A lakehouse is a new DM architecture that enables users to do everything from BI, SQL analytics, data science, and ML on a single platform. 
* The lakehouse takes an opinionated approach to building data lakes by adding data warehousing attributes — reliability, performance, and quality, 
  while retaining the openness and scale of data lakes
* Delta Lake addresses the data reliability problems that have plagued data lakes, making them data swamps.
* This pattern of building a central, reliable, and efficient single source of truth for data in an open format for use cases ranging from BI to ML 
  with decoupled storage and compute is the foundation of the lakehouse approach.

## It supports
* ACID transactions
* Handling large metadata - Delta Lake stores the metadata information of a table or directory in the transaction log instead of the metastore. 
* Indexing
* Schema validation and management - Delta Lake automatically validates that the schema of the DataFrame being written is compatible with the schema 
  of the table
* Unified streaming and batch data processing
* Data versioning and time travel
* Audit log

![image](https://github.com/satyamsingh1004/Databricks/assets/18613788/30392445-32b5-4ba2-9175-ca448ee7ba15)

![image](https://github.com/satyamsingh1004/Databricks/assets/18613788/f9d492a2-9c66-4bc3-9afc-61699fed0b7d)


## Delta Engine
* Delta Engine comprises three critical components:
* Vectorized query engine:  This includes a new massively parallel processing (MPP) engine built from scratch in C++ and a fully vectorized engine for 
  modern Single nstruction, Multiple Data (SIMD) hardware.
* Improved query optimizer:  An improved cost-based optimizer for better physical plans is included as well as an adaptive query execution that can 
  dynamically re-plan while executing. This also includes dynamic partition pruning and runtime filters to skip irrelevant data
* Intelligent caching: Delta Engine automatically caches input data and load balances across a cluster. It also leverages the advances in non-volatile 
  memory express (NVMe) solid-state drive (SSD) hardware with state-of-the-art columnar compression techniques and can improve interactive and 
  reporting workloads performance by up to ten times.


# Terminologies
* Data management (DM) consists of methods, architectural techniques, and tools for gaining access to and managing delivery of data in a consistent 
  way across different data types in a company. The purpose of DM on an enterprise-wide scale is to fulfill all data requirements for use cases, 
  applications, and business processes in a company.