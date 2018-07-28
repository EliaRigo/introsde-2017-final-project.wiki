Here there is a general overiew of the API of the project:
## USER
#### Registration
* **_POST_** _< pcsl-URL >_ /general/person<br/>
`{`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`"firstname": "Paperino",`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`"lastname": "Rossi",`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`"birthdate": "1990-01-01",`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`"isAdmin": 1,`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`"workHourStart": "08:00",`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`"workHourEnd": "13:00",`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`"username": "paper",`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`"password": "password123"`<br/>
`}`
#### Login
* **POST** _< pcsl-URL >_ /general/login<br/>
`{`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`"username": "paper",`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`"password": "password123"`<br/>
`}`
#### List of my activity 
* **GET** _< pcsl-URL >_ /general/person/{id_person}/activity<br/>
`[`<br/>
&nbsp;&nbsp;`{`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`"idActivity": 412,`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`"idPerson": 257,`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`"idItem": 373,`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`"date": "2018-09-01",`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`"evaluation": 7,`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`"infoItem": {`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"idItem": 373,`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"name": "Jogging",`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"description": "Jogging near MUSE",`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"date": "2018-06-01 - 2018-09-30",`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"hourStart": "18:00",`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"hourEnd": "19:00",`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`"idDomain": 370`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`}`<br/>
&nbsp;&nbsp;`}`<br/>
`]`<br/>

#### List of available domains
* **GET** _< pcsl-URL >_ /general/domain<br/>
`[`<br/>
&nbsp;&nbsp;`{`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`"idDomain": 370,`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`"name": "Outdoor"`<br/>
&nbsp;&nbsp;`}`<br/>
`]`<br/>

#### List of available items
* **GET** _< pcsl-URL >_ /general/item<br/>
`[`<br/>
&nbsp;&nbsp;`{`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`"idItem": 373,`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`"name": "Jogging",`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`"description": "Jogging near MUSE",`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`"date": "2018-06-01 - 2018-09-30",`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`"hourStart": "18:00",`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`"hourEnd": "19:00",`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`"idDomain": 370`<br/>
&nbsp;&nbsp;`}`<br/>
`]`<br/>

#### Adding of new Activity
* **POST** _< pcsl-URL >_ /general/activity<br/>
`{`<br/>
&nbsp;&nbsp;`"idPerson": 257,`<br/>
&nbsp;&nbsp;`"idItem": 374,`<br/>
&nbsp;&nbsp;`"date": "2018-09-01",`<br/>
&nbsp;&nbsp;`"evaluation": 7,`<br/>
`}`<br/>

#### Deleting my Activity
* **DELETE** _< pcsl-URL >_ /general/activity/{id_activity}<br/>

#### Update my Activity
* **PUT** _< pcsl-URL >_ /general/activity/{id_activity}<br/>
`{`<br/>
&nbsp;&nbsp;`"idActivity": 412,`<br/>
&nbsp;&nbsp;`"idPerson": 257,`<br/>
&nbsp;&nbsp;`"idItem": 374,`<br/>
&nbsp;&nbsp;`"date": "2018-09-05",`<br/>
&nbsp;&nbsp;`"evaluation": 10,`<br/>
`}`<br/>

#### Calculate Suggestion
* **GET** _< pcsl-URL >_ /general/person/{id_person}/calculate-suggestion<br/>
`{`<br/>
&nbsp;&nbsp;`"dateAdded": "2018-07-28",`<br/>
&nbsp;&nbsp;`"evaluation": -1, #It is only a suggestion it will be added in a second call`<br/>
&nbsp;&nbsp;`"idItem": 373,`<br/>
&nbsp;&nbsp;`"idPerson": 257,`<br/>
&nbsp;&nbsp;`"idSuggestion": 0 #It is only a suggestion it will be added in a second call`<br/>
`}`<br/>

#### Save Suggestion
* **POST** _< pcsl-URL >_ /general/suggestion<br/>
`{`<br/>
&nbsp;&nbsp;`"dateAdded": "2018-07-28",`<br/>
&nbsp;&nbsp;`"evaluation": 10,`<br/>
&nbsp;&nbsp;`"idItem": 373,`<br/>
&nbsp;&nbsp;`"idPerson": 257,`<br/>
`}`<br/>

#### Get list of suggestion
* **GET** _< pcsl-URL >_ /general/person/{id_person}/suggestion<br/>
`[`<br/>
&nbsp;&nbsp;`{`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`"dateAdded": "2018-09-02",`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`"evaluation": 6,`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`"idItem": 375,`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`"idPerson": 257,`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`"idSuggestion": 382`<br/>
&nbsp;&nbsp;`}`<br/>
`]`<br/>

## ADMIN
#### Add new item
* **POST** _< pcsl-URL >_ /general/item<br/>
`{`<br/>
&nbsp;&nbsp;`"name": "Kick-boxing",`<br/>
&nbsp;&nbsp;`"description": "Kick-boxing in S. Bartolomeo gym",`<br/>
&nbsp;&nbsp;`"date": "2018-06-01 - 2018-09-30",`<br/>
&nbsp;&nbsp;`"hourStart": "20:00",`<br/>
&nbsp;&nbsp;`"hourEnd": "21:00",`<br/>
&nbsp;&nbsp;`"idDomain": 371`<br/>
`}`<br/>

#### Add new domain
* **POST** _< pcsl-URL >_ /general/domain<br/>
`{`<br/>
&nbsp;&nbsp;`"name": "Martial Arts"`<br/>
`}`<br/>

#### Update item
* **PUT** _< pcsl-URL >_ /general/item<br/>
`{`<br/>
&nbsp;&nbsp;`"idItem": 371,`<br/>
&nbsp;&nbsp;`"name": "Karate",`<br/>
&nbsp;&nbsp;`"description": "Karate in S. Bartolomeo gym",`<br/>
&nbsp;&nbsp;`"date": "2018-06-01 - 2018-10-30",`<br/>
&nbsp;&nbsp;`"hourStart": "20:30",`<br/>
&nbsp;&nbsp;`"hourEnd": "21:30",`<br/>
&nbsp;&nbsp;`"idDomain": 371`<br/>
`}`<br/>

#### Update domain
* **PUT** _< pcsl-URL >_ /general/domain<br/>
`{`<br/>
&nbsp;&nbsp;`"idDomain": "Martial Art"`<br/>
&nbsp;&nbsp;`"name": "Japanese Martial Art"`<br/>
`}`<br/>

#### Delete item
* **DELETE** _< pcsl-URL >_ /general/item/{id_item}<br/>

#### Delete domain
* **DELETE** _< pcsl-URL >_ /general/domain/{id_domain}<br/>