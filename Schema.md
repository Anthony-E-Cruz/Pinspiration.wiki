# Database Schema 
## Users 
Column Name | Data Type | Details 
------------ | ------------- | -------------
id | integer | not null, primary key
username | string | not null, indexed, unique
email | string | not null, indexed, unique
password_digest | string | not null
session_token | string | not null, indexed, unique

## Collages 
Column Name | Data Type | Details 
------------ | ------------- | -------------
id | integer | not null, primary key
title | string | not null, unique
description | string | not null
creator_id | integer | not null, unique
private | boolean | not null

* **creator_id** references **users**

## Images
Column Name | Data Type | Details 
------------ | ------------- | -------------
id | integer | not null, primary key
title | string | not null, unique
description | string | not null
uploader_id | integer | not null, indexed, foreign key
collage_id | array | length: {minimum: 1}, indexed, foreign key

**creator_id** references **users id**   
**collage_id** references **collages id**