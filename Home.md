# Documentation

## Installation
Gutefrage API can be installed like every other python package: `pip install gutefrage`

## Getting started
In this example we are going to mark a question from gutefrage.net as liked.
First we have to create a new client with username and password:
```python 
import gutefrage as gf

gfclient = gf.gutefrage("username", "password")
```
To interact with an specific question we need its **id**. To get the id we need its **stripped_title**. The stripped_title can be found in the last part of its url called like this:

The Url: `https://www.gutefrage.net/frage/wie-berechnet-man-die-quadratwurzel-aus-625`

stripped_title: `wie-berechnet-man-die-quadratwurzel-aus-625`

To get the questions id we can use `.convert_to_id(string)`:
```python 
stripped_title = "wie-berechnet-man-die-quadratwurzel-aus-625"

id = gfclient.convert_to_id(title)
print(id)
```
What now is printed in the console is the question's id! For this question it's `57753709`.
Now we have the id we can get the question by id:
```python 
id = 57753709 
question = gf.question(id)
```
Now we've got the question, we can get lot of information about it:
```python 
information = question.info()
```
And we can finally give it a like!
```python 
question.like
```

## Classes and functions

### `gutefrage(username, password)`
Creates a new gutefrage.net client and logs in to an existing account.

Param | Type | Description
--- | --- | ---
username | `string` | username for a gutefrage.net account
password | `string` | password for a gutefrage.net account

### `gutefrage.convert_to_id(stripped_title)` => `int`
Gets the questions ID by stripped title. Returns the ID as `integer`

Param | Type | Description
--- | --- | ---
stripped_title | `string` | last part of questions url

### `gutefrage.convert_to_stripped(id)` => `string`
Converts the questions ID into a stripped_title. Returns the stripped title as `string`

Param | Type | Description
--- | --- | ---
id | `int` | question id

### `gutefrage.question(id)` => `_question()`
Gets the question by id. Returns a question class

Param | Type | Description
--- | --- | ---
id | `int` | question id

### `_question().reply(message)`
Replies a question

Param | Type | Description
--- | --- | ---
message | `string` | message to reply

### `_question().info()` => `string`
Returns information aubout the question in JSON format as `string`.

### `_question().like`
Likes a question.

### `new(amount)` => `list`
Returns the newest questions on gutefrage.net as JSON formatted `list`

Param | Type | Description
--- | --- | ---
amount | `int` | the amount of requested question
