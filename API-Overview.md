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
* **GET** _< pcsl-URL >_ /general/person/{id}/activity<br/>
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

















## ADMIN