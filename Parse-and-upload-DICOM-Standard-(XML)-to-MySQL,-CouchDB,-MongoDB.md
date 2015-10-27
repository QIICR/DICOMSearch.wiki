This page represents a guide for parsing and uploading the DICOM Standard (in XML file format) to a database (MySQL, CouchDB, MongoDB)

### CouchDB ###
TODO

### MongoDB ###
**Requirements**:

1. pymongo - https://pypi.python.org/pypi/pymongo/
2. MongoDB installation


**Steps**

1. use command line and browse to root directory of DICOMSearch. Then execute the following line (replace **XML_DICOM_SOURCE_DIRECTORY** and make sure that `bin/mongod` is running. ):

  `python DICOMSearch.py -i XML_DICOM_SOURCE_DIRECTORY -db mongo`

  See help by typing: `python DICOMSearch.py -h`

2. After parsing you can check if anything has been written into your database. Run the following code from your mongoDB installation directory:

  1. `mongo`
  2. `show dbs`
  3. `use dicom_standard_2015c`
  4. `db.documents.find()` - you should see a bunch of JSON data displayed if the parsing was successful

3. Now you could setup ElasticSearch in combination with MongoDB in order to do fuzzy search.

### MySQL ###
TODO