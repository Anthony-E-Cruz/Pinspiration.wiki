# Database Schema 
## Users 
Column Name | Data Type | Details 
------------ | ------------- | -------------
id | integer | not null
username | string | not null, indexed, unique
email | string | not null, indexed, unique
password_digest | string | not null
session_token | string | not null, unique

## Collages
Column Name | Data Type | Details 
------------ | ------------- | -------------
id | integer | not null
title | string | not null, unique
description | string | not null
creator_id | integer | not null, unique

## Collages
Column Name | Data Type | Details 
------------ | ------------- | -------------
id | integer | not null
title | string | not null, unique
description | string | not null
creator_id | integer | not null, unique


