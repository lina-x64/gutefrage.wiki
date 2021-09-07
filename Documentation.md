# Classes and functions

### `gutefrage(username, password)`
Creates a new gutefrage.net client and logs in to an existing account.

Param | Type | Description
--- | --- | ---
username | `string` | username for a gutefrage.net account
password | `string` | password for a gutefrage.net account

### `gutefrage.convert_to_id(title)` => `int`
Gets the questions ID by title. Returns the ID as `integer`

Param | Type | Description
--- | --- | ---
title | `string` | last part of questions url

### `gutefrage.convert_to_url(id)` => `string`
Converts the questions ID in the questions URL. Returns the Url as `string`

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
