# Kitchenalia Web Services API

## Introduction

This page contains a description of the API's included in the Kitchenalia Genero Mobile demo.

All APIs are of the form <ip-address>/ws/r/kitchenalia/<method-name>?<arguments>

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
TODO: Replace with description for API

#### Arguments
TODO: Replace with arguments used for each API

#### Sample



### get_group_analysis

#### Description
TODO: Replace with description for API

#### Arguments
TODO: Replace with arguments used for each API

#### Sample

### get_time_analysis

#### Description
TODO: Replace with description for API

#### Arguments
TODO: Replace with arguments used for each API

#### Sample

### get_time_group_analysis

#### Description
TODO: Replace with description for API

#### Arguments
TODO: Replace with arguments used for each API

#### Sample
        
### get_order

#### Description
TODO: Replace with description for API

#### Arguments
TODO: Replace with arguments used for each API

#### Sample

### get_product

#### Description
TODO: Replace with description for API

#### Arguments
TODO: Replace with arguments used for each API

#### Sample

### get_product_group

#### Description
TODO: Replace with description for API

#### Arguments
TODO: Replace with arguments used for each API

#### Sample        

### get_product_image

#### Description
TODO: Replace with description for API

#### Arguments
TODO: Replace with arguments used for each API

#### Sample

### get_product_image_file

#### Description
TODO: Replace with description for API

#### Arguments
TODO: Replace with arguments used for each API

#### Sample

### get_supplier

#### Description
TODO: Replace with description for API

#### Arguments
TODO: Replace with arguments used for each API

#### Sample

## Writes

### phone_home

#### Description
TODO: Replace with description for API

#### Arguments
TODO: Replace with arguments used for each API

#### Sample

### register_device

#### Description
TODO: Replace with description for API

#### Arguments
TODO: Replace with arguments used for each API

#### Sample

### create_customer

POST

#### Description
TODO: Replace with description for API

#### Arguments
TODO: Replace with arguments used for each API

#### Sample

### create_order

POST

#### Description
TODO: Replace with description for API

#### Arguments
TODO: Replace with arguments used for each API

#### Sample


       
## Other

###favicon.ico

When called from a browser, the browser will make a request for the favicion.ico.  This code prevents any errors being reported for this error

       

       



     


