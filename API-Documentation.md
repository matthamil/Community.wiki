# API Documentation

## Table of Contents

* Organizations
  * [Get an Organization](#get-an-organization)
    * [by ID](#organization-by-id)
    * [by Location)(#organization-by-location)
    * [all organizations](#get-all-organizations)
  * [Creating an Organization](#creating-an-organization)
  * [Editing an Organization](#editing-an-organization)
  * [Deleting an Organization](#deleting-an-organization)

## Get an Organization

####Organization by ID

Get information about a specific organization

`GET http://localhost:5000/organization/id?=2`

Success Response:

```json
{
  "organizationId": 1,
  "name": "Nashville Software School",
  "description": "Nashville Software School (NSS) is a place where a person with aptitude, motivation, passion, and commitment can learn the craft of software development.",
  "city": "Nashville",
  "state": "TN",
  "isActive": true,
  "organizer": {
    "firstName": "Steve",
    "lastName": "Steverson",
    "city": "Nashville",
    "state": "TN",
    "id": "b00c39d1-314c-46f5-9b9f-f875b289bf32"
  },
  "dateCreated": "2016-12-11T06:57:47"
}
```

## Creating an Organization

Creates a new organization assigning the logged in user as the organizer.

`POST http://localhost:5000/organization/create/`

Request Body:

```json
{
  "name": "Nashville Software School",
  "description": "Revolutionizing tech education",
  "city": "Nashville",
  "state": "TN"
}
```

Success Response:

```json
{
  "organizationId": 2,
  "name": "Nashville Software School",
  "description": "Revolutionizing tech education",
  "city": "Nashville",
  "state": "TN",
  "isActive": true,
  "organizer": {
    "firstName": "Matt",
    "lastName": "Hamil",
    "city": "Nashville",
    "state": "TN",
    "id": "cd377dd3-f75e-4ad9-b35c-9aba57a76878"
  },
  "dateCreated": "2016-12-10T22:48:47"
}
```

## Editing an Organization

Edits an existing organization created by the logged in user as the organizer.

`POST http://localhost:5000/organization/edit/`

Request Body:

```json
{
  "OrganizationId": 2,
  "Name": "Nashville Software School",
  "Description": "We love programming!",
  "City": "Nashville",
  "State": "TN",
  "IsActive": true
}
```

Success Response:

```json
{
  "organizationId": 2,
  "name": "Nashville Software School",
  "description": "We love programming!",
  "city": "Nashville",
  "state": "TN",
  "isActive": true,
  "organizer": {
    "firstName": "Matt",
    "lastName": "Hamil",
    "city": "Nashville",
    "state": "TN",
    "id": "cd377dd3-f75e-4ad9-b35c-9aba57a76878"
  },
  "dateCreated": "2016-12-10T22:48:47"
}
```

Error Response:

```json
{
  "error": "Can't find organization with id 3 organized by user Matt Hamil with user id cd377dd3-f75e-4ad9-b35c-9aba57a76878.",
  "statusCode": "400"
}
```

## Deleting an Organization

Deletes an existing organization created by the logged in user as the organizer.

`DELTE http://localhost:5000/organization/delete/2`

Success Response:

`Status Code 204 No Content`

Error Response:

```json
{
  "error": "Can't find organization with id 3 organized by user Matt Hamil with user id cd377dd3-f75e-4ad9-b35c-9aba57a76878.",
  "statusCode": "400"
}
```