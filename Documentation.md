# Overview
This is the Documentation.
## Database diagram
![Databas Diagram](https://github.com/Chasbrot/OpenFestivalManager/blob/main/Database_Diagarm.png)
## Architecture
![System architecture](https://github.com/Chasbrot/OpenFestivalManager/blob/main/Architecture.PNG)


# WebApp
The webapp is available over the normal URL. 
* / provides the main entrypoint for users from which they navigate to all sites. 
* /admin provides the admin UI
* /personal provides the main service personal ui
* /station provides all station service

# REST API

The REST API is hosted under /rest with the following grouped Endpoints available:

## WebApp Endpoints:
* station
* tablegroup
* table
* session
* order
* category
* paymentmethod
* product
* alerttypes
* ingredient
* variation
* account
* billing

## Management Endpoints:
* system
* statistics

For detailed request requirements please refer to the source code.
