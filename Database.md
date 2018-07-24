## Database diagram
![Database Image](https://i.imgur.com/OZLYgox.png)

## Tables and fields
### Domain
* IdDomain **PK** _int_
* Name **INDEX** _string_

### Item
* IdItem PK int
* IdDomain **FK** _int_ _<Domain.IdDomain>_
* Name **INDEX** _string_
* Description _string_
* Date _date_
* HourStart _hour_
* HourEnd _hour_

### Person
* IdPerson **PK** int
* Firstname _string_
* Lastname _string_
* Birthdate _string_
* IsAdmin _boolean_
* WorkHourStart _hour_
* WorkHourEnd _hour_
* Username **UNIQUE** _string_
* Password _string_

### Activity
* IdActivity **PK** _int_
* IdItem **FK** _int_ _<Item.IdItem>_
* IdPerson **FK** _int_ _<Person.IdPerson>_
* Date _date_
* Evaluation _int_

### Suggestion
* IdSuggestion **PK** int
* IdPerson **FK** _int_ _<Person.IdPerson>_
* IdItem **FK** _int_ _<Item.IdItem>_
* DateAdded _date_
* Evaluation _int_
