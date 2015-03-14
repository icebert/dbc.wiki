There are a lot of work remain to be done to make the DBC a complete DBMS. The fellowing are some important points.

### To do list: 
 * Put all the file descriptors in a pool to manage them so as not to open the same file twice at the same time.

 * Create the restrains like check and unique and so on for the system catalog table when creating a database, this can be done be execute a script.

 * When adding a container to a tablespace, we should add a record to the SYS.TABLEAT for the tables that stored in this tablespace.

 * Create the primary key foreign key and other restrains when creating a table.

 * Execute all the constrains and triggers when changes are made to the data.

 * Handle exceptions when executing.

 * Privilege control remain to be done.

 * Iterator of a index and delete keywords from a index should be implemented.

 * Table joins, sort, distinct, aggregations remain to be implemented.

 * Back up, restore, recovery from break down should be added.

 * Rollback and rollforward need to be done.

 * Manage all the locks allocated in a transaction.

 * Detect of deadlock.

 * More work should be done to complete the SELECT.