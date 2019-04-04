# Code Structure #
The backend for Gamma is constructed into layers, three layers and surrounding helpers, all detailed below, **Controllers**, **Services**, and **Repository** and all references goes from the **controller** to the **services** to the **repository**.

## Controllers ##
**Controllers** are the connection to the outside world, they receive a **request** from the frontend, via http requests for some data, they then decide which **services** are needed to retrieve it and how the data should be processed. The result is then returned by a **response**

## Services ##
The main data processing and data retrieving is done by the **services**, they are also the only package that is allowed to have a connection to the **repository**, should not have access to the **controllers**. 

## Repositories ##
Repositories handle retrieving data from the database, and act as substitutes to SQL queries, they match database entries on some given attribute of the row, and return an **entity** object representing the query.

## Entity ##


## Requests ##

## Responses ##


# ADD AN IMAGE #
