# Util.js
---
Util is a library under construction with many capabilities.To Use a util function you could follow the example below:
`util.function()`
---
### util.nxtDay(): Function
_Returns date of the next day (day, date m y h:min:sec UTC)_

`util.nxtDay() //Tue, 21 Dec 2000 1:20:40 UTC`
---
### util.generateID(num): Function
_Returns unique ID with <num> characters_

`util.generateID(7) // yU4lt86`
---
### util.cookie: Object
**util.cookie.set(key,value, expday)**: Function

_Creates new cookie which expires at <expday>(by default set to expire the next day)_:
---
`util.cookie.set('name','John Doe',util.nxtDay())`
---
** util.cookie.get(name)**: Function

_Return cookie with the name <name>_

`util.cookie.get('name') //John Doe'`
---
**util.cookie.delete(name)**: Function

_Deletes cookie with name <name>_

`util.cookie.delete('name')`;
---
### util.URLparams: Object
---
**util.URLparams.get(name)**:Function

_Returns value of the query string variable <name>_

`util.URLparams.get('q') //true`
---
**util.URLparams.update(name,value)**:Function

_Updates value of the query string variable <name> to <value>_

`util.URLparams.update('q',false)`
---






