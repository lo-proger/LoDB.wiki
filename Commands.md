# Commands

Note:
arg Argument

### EXIT

##### Description:

The command closes the application after 1-2 seconds. The command has no arguments. 

##### Versions:

Added to [Beta-v.0.0.1](https://github.com/lo-proger/lodb/tree/beta-v.0.0.1 (released)). There were no changes. It is currently supported.

### CREATE DATABASE arg

##### Description:

The team creates a database. The command requires 1 argument, the rest will be ignored or there will be an error.

##### Versions:

Added to [Beta-v.0.0.1](https://github.com/lo-proger/lodb/tree/beta-v.0.0.1 (released)). There were no changes. It is currently supported.

### SHOW DATABASE 

##### Description:

The command shows a list of databases. The command has no arguments. 

##### Versions:

Added to [Beta-v.0.0.1](https://github.com/lo-proger/lodb/tree/beta-v.0.0.1 (released)). There were no changes. It is currently supported.

### DROP DATABASE arg

##### Description:

The command deletes the database. The command requires 1 argument, the rest will be ignored or there will be an error.

##### Versions:

Added to [Beta-v.0.0.1](https://github.com/lo-proger/lodb/tree/beta-v.0.0.1 (released)). There were no changes. It is currently supported.

### USE arg

##### Description:

The command specifies the database to use. The command requires 1 argument, the rest will be ignored or there will be an error. The CREATE TABLE arg command requires executing this command (USE arg) before use. 

##### Versions:

Added to [Beta-v.0.0.2](https://github.com/lo-proger/lodb/tree/beta-v.0.0.2 (released)). There were no changes. It is currently supported.

### CREATE TABLE arg

##### Description:

The command creates a table. The command requires 1 argument, the rest will be ignored or there will be an error. It is required to use the USE arg first.

##### Versions:

Added to [Beta-v.0.0.2](https://github.com/lo-proger/lodb/tree/beta-v.0.0.2 (released)). There were no changes. It is currently supported.