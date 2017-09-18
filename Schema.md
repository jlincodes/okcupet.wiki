Database Schema

## Users
|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`username`|string|not null, indexed, unique|
|`email`|string|not null, indexed, unique|
|`img_url`|string|not null|
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|
|`location`|String|not null|
|`summary`|String|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

## Question
|column name|data type|details|
|---|---|---|
|`title`|text||
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

## Answer
|column name|data type|details|
|---|---|---|
|`body`|text|not null|
|`question_id`|integer|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

## Response
|column name|data type|details|
|---|---|---|
|`answer_id`|integer|not null|
|`user_id`|integer|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

## Messages
|column name|data type|details|
|---|---|---|
|`author_id`|integer|not null|
|`body`|text|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
