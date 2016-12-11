# API Documentation

## Table of Contents

* Organizations
  * [Get an Organization](#get-an-organization)
    * [by ID](#organization-by-id)
    * [by Organizer ID](#by-organizer-id)
    * [by Location](#organization-by-location)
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

####By Organizer Id

Get information about an organization(s) organized by a user with a specific ID.

`GET http://localhost:5000/organization/organizerId?=b00c39d1-314c-46f5-9b9f-f875b289bf32`

Success Response:

```json
[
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
]
```

####By Location

Get information about organization(s) in a specific location. Search by city, state, or both.

`GET http://localhost:5000/organization/location?city=Nashville`

or

`GET http://localhost:5000/organization/location?state=TN`

or

`GET http://localhost:5000/organization/location?city=Nashville&state=TN`

Success Response:

```json
[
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
]
```

####All Organizations

This returns all active organizations.

`GET http://localhost:5000/organization/all/`

Success Response:

```json
[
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
  },
  {
    "organizationId": 2,
    "name": "Southern Pines Animal Shelter",
    "description": "Southern Pines Animal Shelter is an open admission shelter, meaning dogs and cats are accepted without regard to health, age, or perceived adoptability.",
    "city": "Hattiesburg",
    "state": "MS",
    "isActive": true,
    "organizer": {
      "firstName": "Logan",
      "lastName": "Slater",
      "city": "Hattiesburg",
      "state": "MS",
      "id": "dc93d72d-9dfa-418c-9179-ae347b6dc193"
    },
    "dateCreated": "2016-12-11T06:57:47"
  },
  {
    "organizationId": 3,
    "name": "Gulf Coast Audiology Association",
    "description": "Offering free hearing assessments to those in need.",
    "city": "Gulfport",
    "state": "MS",
    "isActive": true,
    "organizer": {
      "firstName": "Brian",
      "lastName": "Baker",
      "city": "Gulfport",
      "state": "MS",
      "id": "95deca07-bea0-4732-a28d-3404e99f05f4"
    },
    "dateCreated": "2016-12-11T06:57:47"
  }
]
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