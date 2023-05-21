# Company
## Create Company
Creates company based on provided parameters.
### Authentication
### URL
`POST /companies`
### Request Parameters
| Parameter  | Type | Description | Requirement Type |
| ------------- | ------------- | -------------- | ------------ |
| name  | string  | Desired name of the company being created | Required |
### Example Request
_here might have been TS request_
```json
{
    "name": "HeadHunter"
}
```
### Response Parameters
| Parameter  | Type | Description |
| ------------- | ------------- | -------------- |
| id  | long  | id of the created company |
| name  | string  | Name of the created company |

### Example Response
```json
{
    "id": 2,
    "name": "HeadHunter"
}
```

### Read Company
### Update Company
### Delete Company

## User
### Create
### Read
### Update
### Delete

## Radar
This entity is not a full radar, it contains only following fields:
```
id
name
company_id
author_id
creation_time
last_change_time
```
Last two fields does not include in response. If you nevertheless need them, just tell me.
### Create
request:
```json
{
    "name": "first_test_radar_2",
    "authorId": 1,
    "companyId": 1
}
```
response:
```json
{
    "id": 4,
    "name": "first_test_radar_2",
    "authorId": 1,
    "companyId": 1
}
```

### Read
Here you can get radar by it's id or all radars of the company:
### Update
### Delete

## Quadrants
### Create
### Read
### Update
### Delete

## Rings
### Create
### Read
### Update
### Delete

## Blips
### Create
### Read
### Update
### Delete

## Blip events
### Create
### Read
### Update
### Delete

## Radar versions
### Create
### Read
### Update
### Delete

## Container
### Create
### Read
### Update
### Delete