Welcome to the jsonsimplestorage wiki!

## Developer's Note

JsonSimpleStorage, as name suggests, is a simple solution for storing data using json format. It maybe not the fastest approach to data storage, but it is enough for a small project where database connection is not required or available. JsonSimpleStorage supports also relations between data what allows to produce complex structures.

### Getting started

We simply start by including JSONSimpleStorage in our project.

`require 'src\jagusiak\JSONSimpleStorage\JSONSimpleStorage.php';`

In next step we create class for out storage, ie: DriversStorage

`class DriverStorage extends JSONSimpleStorage {}`

If we want to define where files should be stored, we can add following constant:

`class DriverStorage extends JSONSimpleStorage { const STORE_DIR = '/tmp/json_storage/'; }`

**NOTE**: directory must end with '/'

Data will be stored in file named DriverStorage.json in location we introduced in previous step. If we not set STORE_DIR, data will be stored in location of JSONStorage.php file. 

### Getting started with composer

Install composer and run command:

`php composer.phar install`

Then, you can use following code to initialize project:

`require __DIR__ . '/vendor/autoload.php';`

`use \Jagusiak\JSONSimpleStorage;`

Then create storage using given code:

`class DriverStorage extends JSONSimpleStorage\JSONSimpleStorage {}`


### Store data

Let's put some driver name in storage:

`$driverStorage = DriverStorage->getInstance(); `

`$driverStorage->set(['name' => 'Nico'], 'nico');`

Second argument is optional - it determines id of single entry. In case above, entry will be identified by string value 'nico'. If we don't pass this argument, storage will auto assign next integer number starting from 0:

`$intId = $driverStorage->set(['name' => 'Nico']);`

**NOTE:** mixing two given approaches is possible, but may create data damages in future, for instance:

`$intId = $driverStorage->set(['name' => 'Nico'], 0);`

`$intId = $driverStorage->set(['name' => 'Nico']); // will override previous one`

Be careful using that feature.

To store data on disk, there is a need to invoke save on JSONSimpleStorage object:
`$driverStorage->save();`

### Load data

Data is loaded automatically when object is created (first getInstance invokation). To get data you may use:
* `getIds()` - it returns all ids which are stored (for our first example, it would be single element array ['nico'])
* `getAll()` - it returns associative array of data in format: id => data (for our first example, it would be single element array ['nico' => ['name' => 'Nico']])
* `getById($id, $cascade = false)` - it returns single element by $id. Usage of second argument will explained in further part,
* `getAllWhichHasOne($foreignId, \JSONStorage $object, $cascade = false)` - it returns specific data records - it will be explained if further part.

_Examples:_

`$driverStorage->set(['name' => 'Nico'], 'nico');`

`$driverStorage->set(['name' => 'Roman', 'owner' => true], 'roman');`

`$ids = $driverStorage->getIds(); // $ids = ['nico', 'roman']`

`$drivers = $driverStorage->getAll(); // $drivers = ['nico' => ['name' => 'Nico'], 'roman' => ['name' => 'Roman', 'owner' => true]]`

`$driver = $driverStorage->getById('roman'); // $driver =['name' => 'Roman', 'owner' => true]`

### Delete

To delete data please use:

`delete($id, $cascade = false)` 

where $id identifies record to delete, $cascade will be explained in further part

_Example:_

`$driverStorage->delete('roman');`

## Setting relations

JSONSimpleStorage allows to define relations between stored records in dynamic way (it doesn't demand to define them before first data insert).

Let's assume that we have a simple relation in our data - drivers have cars, they can have more than one. These example shows how content is built:

`class DriverStorage extends JSONSimpleStorage {}`

`class CarStorage extends JSONSimpleStorage {}`
 
`$driverStorage =  DriverStorage->getInstance();`

`$carStorage =  CarStorage->getInstance();`

`$driverStorage ->set(['name' => 'Nico'], 'nico');`

`$driverStorage ->set(['name' => 'Roman'], 'roman');`

`$carStorage ->set(['model' => 'BMW i5'], 'bmw5');`

`$carStorage ->set(['model' => 'Porsche Cayman'], 'cayman');`

`$carStorage ->set(['model' => 'Opel Astra'], 'astra');`

## Creating relation

We would like to set relation where driver have cars. It can be done in two ways using functions:
* `hasOne($id, \JSONStorage $foreignStorage, $foreignId)` tells that data record identified by $id has exactly one record identified by $foreignId from storage foreignStorage - in our example, car would have one driver,
*  `hasMany($id, \JSONStorage $foreignStorage, $foreignIds)` tells that data record identified by $id has many record identified by $foreignIds (array) from storage foreignStorage - in our example, driver would have many cars

For our example we can define relations in two ways:

1. using `hasMany`
 
`$driverStorage->hasMany('nico', $carStorage , ['bmw5', 'cayman']);`

`$driverStorage->hasMany('roman', $carStorage , ['astra']);`

2. using `hasOne`

`$carStorage->hasOne('bmw5', $driverStorage, 'nico');`

`$carStorage->hasOne('cayman', $driverStorage, 'nico');`

`$carStorage->hasOne('astra', $driverStorage, 'roman');`

**Note:** No matter which approach will be used (1 or 2) - result will be the same.

## Load related records

Let's go back to methods:

* `getById($id, $cascade = true)`

when second argument is passed, method will return data merged with other records which are in hasOne relation.

_Example:_

`$data = $carStorage->getById('bmw5', true); // $data = ['model' => 'BMW i5', 'name' => 'Nico']`

**Note:** If fields have the same name, values from parent ($carStorage) will be taken.

* `getAllWhichHasOne($foreignId, \JSONStorage $foreignStorage, $cascade = false)`

it return all records which have relation hasOne set to record identified by $foreignId in foreignStorage (cascade works in the same way as in the method before)

_Example:_

`$data = $driverStorage->getById('bmw5', true); // $data = ['model' => 'BMW i5', 'name' => 'Nico']`

## Delete data in relations

Let's go back to method:

`delete($id, $cascade = false)`

Setting second argument as a true, will trigger cascade delete of records. If record has relation  hasMany, all related records will be deleted.

_Example:_

`$driverStorage->delete('nico', true); // will remove 'bmw' and 'cayman' records from $carStorage`

`$carStorage->delete('bmw', true); // will not remove 'nico' records from $driverStorage`