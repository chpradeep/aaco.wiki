Welcome to the aaco wiki!

## Admin services
### Subscribe to the application
* create admin account
* create new museum entity
* create iot devices with device hive as per the subscription plan
* crete network/devicetypes/keys

### Upgrade/Downgrade subscriptions
* Authenticate admin
* Update devices/networks/devicetypes/keys 

### Unsubscribe to the application
* Authenticate by admin
* Delete admin account
* Delete museum entity
* Delete all Devices/networks/keys devicehive

### Modify Museum data
* Authenticate admin
* Upgate museum details

### Create new User
* Auth admin
* Return user

### Update user roles
* Auth admin
* Updat and Return user

### Delete user
* Auth admin
* Delete user

### Get all users
* Auth admin
* return array of users

***
## User Services

### Login
* Auth Admin/user
* return key

### Modify Admin/User Profile
* Authenticate admin/user
* Update admin entity

### Get Museum details
* Auth Admin/user
* Return museum detaisl by user id

### Get User profile
* Auth Admin/user
* Return user proile

***

## Floor Management 
### Create Floor
* Auth admin
* Validate Museum
* Create Museum with Museum 
* update Museum
* return id

### Update floor
* Auth admin
* Update museum by id
* reutrn updated museum

### Delete floor
* Auth admin
* Delete floor from museum
* Delete museum by id
* Return status

### Get floor info
* Auth admin/user
* Get all floors list by museumid
* Return array of floors

### Get floor details by id
* Auth admin/user
* Get floor details with by id
* Return floor data


***

## Gallery Management
### Create Gallery by floor id
* Auth admin/user
* create gallery
* update floor
* return gallery

### Update Gallery by gallery id
* Auth admin/user
* update floors if gallery is moved to another floor 
* update and return gallery

### Remove Gallery by gallery id
* Auth admin/user
* Delete Gallery and update its floor
* Return status

### Get gallery details by its id
* Auth admin/user
* Return gallery by id

### Get all galleries of a floor by floor id
* Auth admin/user
* Return array of galleries of a floor

### Get all galleries of a museum by museum id
* Auth admin
* Return all galleries of the museum


***

## Artefact management
### Create new artefact by gallery id
* Auth admin/user
* create artefact and update gallery
* return artefact

### Update artefact by id
* Auth admin/user
* Update by artefact id
* update artefact if artefact moved to another gallery
* return updated artefact

### Delete artefact by id
* Auth admin/user
* Update gallery
* Delete artefact

### Get artefact details by id
* Auth admin/user
* Return artefact

### Get all artefact by Gallery id
* Auth admin/user
* Return array of artefacts

### Get all artefacts by floor id
* Auth amdin/user
* Return array of artefacts in a floor groub by galleries

### Get all artefacts by museum id
* Auth admin/user
* Return array of artefacts in a museum group by floors and galleries

***

## Device services
### Subscribe to aaco notifications by dh-device-id/key

### Enable AACO notifications by artefact id (Socket)/client-id/artefactid

### On device-hive notifications by aaco-id (mongo-entry)

### Subscribe to IME notifications by dh-device-id/key

### Enable IME notifications by artefact id (Socket)/client-id/artefactid

### On device-hive notifications by IME-ID (mongo-entry)