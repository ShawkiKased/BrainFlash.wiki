**USERS**

|column name|datatype|details|
|-----------|--------|-------|
|id|integer|not null, primary key|
|username|string|not null|
|password_digest|string|not null|
|session_token|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

-unique: username, session_token
-indexed: username, session_token

**DECKS**

|column name|datatype|details|
|-----------|--------|-------|
|id|integer|not null, primary key|
|title|string|not null|
|author_id|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

foreign_key: author_id

**CARDS**

|column name|datatype|details|
|-----------|--------|-------|
|id|integer|not null, primary key|
|question|string|not null|
|answer|string|not null
|deck_id|integer|not null|
|author_id| integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

foreign_keys: deck_id, author_id

**CATEGORIES**

|column name|datatype|details|
|-----------|--------|-------|
|id|integer|not null, primary key|
|name|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|


**TAGS**

|column name|datatype|details|
|-----------|--------|-------|
|id|integer|not null, primary key|
|name|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
