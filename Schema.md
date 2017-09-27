Database Schema

## Users
|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`username`|string|not null, indexed, unique|
|`email`|string|optional|
|`img_url`|string|optional|
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|
|`organization`|boolean|not null|
|`location`|string|optional|
|`summary`|string|optional|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

## Pets
|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`name`|string|not null|
|`animal_type`|string|not null|
|`age`|integer|not null|
|`img_url`|string|not null|
|`location`|string|optional|
|`summary`|string|optional|
|`user_id`|integer|not null, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

## Question
|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`user_question`|text|not_null|
|`pet_question`|text|not_null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

## User_Response
|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`body`|text|not null|
|`question_id`|integer|not null, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

## Pet_Response
|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`body`|text|not null|
|`question_id`|integer|not null, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

## Conversation
|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`sender_id`|integer|not null, foreign key|
|`recipient_id`|integer|not null, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

## Messages
|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`body`|text|not null|
|`author_id`|integer|not null, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
