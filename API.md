# Kitchenalia Web Services API

## Introduction

This page contains a description of the API's included in the Kitchenalia Genero Mobile demo.

All APIs are of the form <ip-address>/ws/r/kitchenalia/_method-name_?_arguments_

Unless stated otherwise, the method used is GET and the data is returned in JSON format.

When data is returned, it will take the form of a JSON string that has the following format

{
count: X,
results : [{"field1":value, "field2": value}, ..., "fieldN": value},{"field1":value, "field2": value}, ..., "fieldN": value},...]
}

where X is the number of rows returned in the results set
and N is the number of fields in the row returned.

## Read Only

### get_customer

#### Description
Returns all the rows from the customer table

#### Arguments
No arguments

#### Sample



### get_group_analysis

#### Description
Returns total sales grouped by product group

#### Arguments
cu_code=_value_ Fitlter values by specified customer code 


#### Sample

### get_time_analysis

#### Description
Returns number of sales lines,and total sales value grouped by year and month

#### Arguments
cu_code=_value_ Filter values by specified customer code
pr_code=_value_ Filter valuus by specified product code
pg_code=_value_ Filter values by specified product group

#### Sample

### get_time_group_analysis

#### Description
Return total sales values grouped by year, month, product group code

#### Arguments
cu_code=_value_ Filter by customer code
su_code=_value_ Filter by supplier code

#### Sample
        
### get_order

#### Description
Return sales order information for a particular order

#### Arguments
oh_code=_value_ Filter by order code

#### Sample

### get_product

#### Description
Return product information

#### Arguments
pg_code=_value_ Filter by product group code

#### Sample

### get_product_group

#### Description
Return all product group information

#### Arguments
-

#### Sample        

### get_product_image

#### Description
Return product image details

#### Arguments
pg_code=_value_ Filter values by product group code
pr_code=_value_ Filter values by product code

#### Sample

### get_product_image_file

#### Description
Returns the product image file for a specified filename

#### Arguments
filename=_value_ Return this filename

#### Sample

### get_supplier

#### Description
Return all the supplier detail

#### Arguments
-

#### Sample

## Writes

### phone_home

#### Description
Writes a record of what device has checked in with the web service and where the device is located

#### Arguments
device_id=_value_ Pass the device id of the device that has accessed the web service
lat=_value_ Pass the latitude of the device that is accessing the web service
lon=_value_ Pass the longitude of the device that is accessing the web service

#### Sample

### register_device

#### Description
Registers the device with the web services. 

#### Arguments
device_id=_value_ Pass the device ID of the device

#### Sample

### create_customer

POST

#### Description
Inserts a new customer into the database

#### Arguments
TODO: Replace with arguments used for each API

#### Sample

### create_order

POST

#### Description
Inserts a new order into the database

#### Arguments
TODO: Replace with arguments used for each API

#### Sample


       
## Other

###favicon.ico

When called from a browser, the browser will make a request for the favicion.ico.  This code prevents any errors being reported for this error

       

       



     


