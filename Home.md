This repository contains the source code for a contact book application developed with JavaEE.
The application contains a REST API developed with JAX-RS 2.0, a PostgreSQL databse using JPA for persistence, and for the logical component it was used EJB3.2.

**Pre requisites**
* Maven
* JDK8
* Web server (it was used JBoss EAP 6.4.6.GA)

**How to deploy**
First it's necessary to build the project 'mvn clean install' this will generate an `.ear` file, after that it must be deployed in a web server and start the web server.
To invoke the REST APIs endpoints it can be used any browser client(for example `Postman`)


**REST Objects**

| **ContactDto**                             | |  |
| ------------------- | ------------------- | ----------------------|
|  Name |  Type | Description |
|  `id` |  Long | contact unique identifier | 
| `name` | String | person name |
| `address`|String| person address|
|`phoneNumbers`|List<**PhoneNumberDto**>| person phone numbers|

| **PhoneNumberDto**                             | |  |
| ------------------- | ------------------- | ----------------------|
|  Name |  Type | Description |
|  `id` |  Long | phone number unique identifier | 
| `description` | String | number description (Ex.: personal number) |
| `number`|String| number|


**REST API**

The base url path of the application is "contactbook/rest"

**`Get all contacts`**

| | |
|---|---|
|**Description**|Get list of all available contacts|
|**Endpoint**|/contact|
|**Method**|GET|
|**Body**|None|

`Responses`

|**Response**|**Content**|**HTTP Code**|
|---|---|---|
|Success|List<**ContactDto**>| 200 Ok |
|Failure|Error| 400 Bad request<br/>500 internal server error |

**`Get contact by id`**

| | |
|---|---|
|**Description**|Get contact by id|
|**Endpoint**|/contact/{id}|
|**Method**|GET|
|**Body**|None|

`Parameters`

|Category |name |type |
|---|---|---|
|Path|id|Long|

`Responses`

|**Response**|**Content**|**HTTP Code**|
|---|---|---|
|Success|**ContactDto**| 200 Ok |
|Failure|Error| 400 Bad request<br/> 404 Not Found <br/>500 internal server error |

**`Create Contact`**

| | |
|---|---|
|**Description**|Create Contact|
|**Endpoint**|/contact|
|**Method**|POST|
|**Body**|**ContactDto**|

`Responses`

|**Response**|**Content**|**HTTP Code**|
|---|---|---|
|Success|**ContactDto**| 201 Created|
|Failure|Error| 400 Bad request<br/> 500 internal server error |

**`Update Contact`**

| | |
|---|---|
|**Description**|Update Contact|
|**Endpoint**|/contact/{id}|
|**Method**|PUT|
|**Body**|**ContactDto**|

`Parameters`

|Category |name |type |
|---|---|---|
|Path|id|Long|

`Responses`

|**Response**|**Content**|**HTTP Code**|
|---|---|---|
|Success|**ContactDto**| 200 Ok|
|Failure|Error| 400 Bad request<br/> 500 internal server error |

**`Delete Contact`**

| | |
|---|---|
|**Description**|Delete Contact|
|**Endpoint**|/contact/{id}|
|**Method**|DELETE|
|**Body**|None|

`Parameters`

|Category |name |type |
|---|---|---|
|Path|id|Long|

`Responses`

|**Response**|**Content**|**HTTP Code**|
|---|---|---|
|Success|None| 204 No Content|
|Failure|Error| 400 Bad request<br/>404 Not Found<br/>500 internal server error |