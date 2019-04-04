# Code Structure #
The backend for Gamma is constructed into layers, three layers and surrounding helpers, all detailed below, **Controllers**, **Services**, and **Repository** and all references goes from the **controller** to the **services** to the **repository**.
Gamma uses a RESTfull implementation called [**Spring**](https://spring.io/docs/reference)

## Controllers ##
**Controllers** are the connection to the outside world, they receive a **request** from the frontend, via HTTP requests for some data, they then decide which **services** are needed to retrieve it and how the data should be processed. The result is then returned by a **response**

## Services ##
The main data processing and data retrieving is done by the **services**, they are also the only package that is allowed to have a connection to the **repository**, should not have access to the **controllers**. 

## Repositories ##
Repositories handle retrieving data from the database, and act as substitutes to SQL queries, they match database entries on some given attribute of the row, and return an **entity** object representing the query. And handle inserting an **entity** object 

## Entity ##
The **Entity** is an object representing an entry in the database, each field of the object is mapped to an attribute of the row. And when reading or writing an entry, the **Entity** is sent or retrieved through the **Repository**

## Requests ##
When the spring framework detects an incoming HTTP request to a specified endpoint, it will try to map the JSON object to a request specified by the endpoint, each key that is successfully mapped is given the value of the key. The controller then receives the object as an representation of the JSON object.

## Responses ##
Once all data has been processed, and the backend is ready to return data corresponding to the request. The backend returns a response corresponding to either a message and a code, or some data and a code. The data is almost always derived by serializing an object and sending it in a JSON form

# ADD AN IMAGE #
