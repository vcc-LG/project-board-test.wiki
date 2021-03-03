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
An `Asset` belongs to a `Site`. It has several properties, including:
- 'AssetType' (an enum with values such as 'GENERATOR' and 'EV_CHARGER'
- 'External_id' 
- 'Properties' (a JSON string containing information such as 'rated_energy')

### Weather data
An orphaned model which contains information pertaining to weather over a time window.
### Carbon intensity report

### Energy price

### Monitoring device
A `Monitoring device` belongs to a `Site`
