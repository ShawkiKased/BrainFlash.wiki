**USERS**

|column name|datatype|details|
|-----------|--------|-------|
|id|integer|not null, primary key|
|username|string|not null,unique|
|email|string|not null, unique|
|password_digest|string|not null|
|session_token|string|not null, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|

**DECKS**

|column name|datatype|details|
|-----------|--------|-------|
|id|integer|not null, primary key|
|title|string|not null|
|author_id|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

**CARDS**

|column name|datatype|details|
|-----------|--------|-------|
|id|integer|not null, primary key|
|title|string|not null|
|deck_id|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

**CATEGORIES**

|column name|datatype|details|
|-----------|--------|-------|
|id|integer|not null, primary key|
|title|string|not null,unique|
|author_id|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

**TAGS**

|column name|datatype|details|
|-----------|--------|-------|
|id|integer|not null, primary key|
|category_id|integer|not null|
|author_id|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
