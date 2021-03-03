## People

### User
A `User` has:
- Typical defaults provided by Django
- One or more `Sites` if they are in the 'Manager' `Usergroup`

### Usergroup
A `User` belongs to a `UserGroup`. There are two `Usergroups`: 'Homeowner' or 'Manager'


***

## Places

### Site
A `Site` belongs to a `User`. 

***

## Things

### Site Report
A `Site Report` belongs to a `Site` and contains a number of properties such as voltage and temperature.


### Asset

### Weather data
An orphaned model which contains information pertaining to weather over a time window.
### Carbon intensity report

### Energy price

### Monitoring device
A `Monitoring device` belongs to a `Site`
