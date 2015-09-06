Welcome to the jsonsimplestorage wiki!

## Developer's Note

JsonSimpleStorage, as name suggests, is a simple solution for storing data using json format. It maybe not the fastest approach to data storage, but it is enough for a small project where database connection is not required or available. JsonSimpleStorage supports also relations between data what allows to produce complex structures.

### Getting started

We simply start by including JSONSimpleStorage in our project.

`require 'src\jagusiak\JSONStorage.php';`

In next step we crate class for out storage, ie: DriversStorage

`class DriverStorage extends JSONSimpleStorage {`

`}`