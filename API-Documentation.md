# API Documentation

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

Server Response:

```json
{
  "organizationId": 1,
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

