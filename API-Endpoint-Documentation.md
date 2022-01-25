# Api Documentation
Api Documentation

## All endpoints

###  lti_authorization_rest_controller

| Method  | URI     | Name   | Summary |
|---------|---------|--------|---------|
| POST | /rest/lti/authz | [create authz using p o s t](#create-authz-using-p-o-s-t) | createAuthz |
| DELETE | /rest/lti/authz/{id} | [delete authz using d e l e t e](#delete-authz-using-d-e-l-e-t-e) | deleteAuthz |
| GET | /rest/lti/authz/{id} | [find by Id using g e t](#find-by-id-using-g-e-t) | findById |
| GET | /rest/lti/authz | [find by key context active using g e t](#find-by-key-context-active-using-g-e-t) | findByKeyContextActive |
| GET | /rest/lti/authz/all | [get authzs using g e t](#get-authzs-using-g-e-t) | getAuthzs |
| PUT | /rest/lti/authz/{id} | [update authz using p u t](#update-authz-using-p-u-t) | updateAuthz |
  


## Paths

### <span id="create-authz-using-p-o-s-t"></span> createAuthz (*createAuthzUsingPOST*)

```
POST /rest/lti/authz
```

#### Consumes
  * application/json

#### Produces
  * */*

#### Parameters

| Name | Source | Type | Go type | Separator | Required | Default | Description |
|------|--------|------|---------|-----------| :------: |---------|-------------|
| lmsLtiAuthz | `body` | [LmsLtiAuthz](#lms-lti-authz) | `models.LmsLtiAuthz` | | ✓ | | lmsLtiAuthz |

#### All responses
| Code | Status | Description | Has headers | Schema |
|------|--------|-------------|:-----------:|--------|
| [200](#create-authz-using-p-o-s-t-200) | OK | OK |  | [schema](#create-authz-using-p-o-s-t-200-schema) |
| [201](#create-authz-using-p-o-s-t-201) | Created | Created |  | [schema](#create-authz-using-p-o-s-t-201-schema) |
| [401](#create-authz-using-p-o-s-t-401) | Unauthorized | Unauthorized |  | [schema](#create-authz-using-p-o-s-t-401-schema) |
| [403](#create-authz-using-p-o-s-t-403) | Forbidden | Forbidden |  | [schema](#create-authz-using-p-o-s-t-403-schema) |
| [404](#create-authz-using-p-o-s-t-404) | Not Found | Not Found |  | [schema](#create-authz-using-p-o-s-t-404-schema) |

#### Responses


##### <span id="create-authz-using-p-o-s-t-200"></span> 200 - OK
Status: OK

###### <span id="create-authz-using-p-o-s-t-200-schema"></span> Schema
   
  

[LmsLtiAuthz](#lms-lti-authz)

##### <span id="create-authz-using-p-o-s-t-201"></span> 201 - Created
Status: Created

###### <span id="create-authz-using-p-o-s-t-201-schema"></span> Schema

##### <span id="create-authz-using-p-o-s-t-401"></span> 401 - Unauthorized
Status: Unauthorized

###### <span id="create-authz-using-p-o-s-t-401-schema"></span> Schema

##### <span id="create-authz-using-p-o-s-t-403"></span> 403 - Forbidden
Status: Forbidden

###### <span id="create-authz-using-p-o-s-t-403-schema"></span> Schema

##### <span id="create-authz-using-p-o-s-t-404"></span> 404 - Not Found
Status: Not Found

###### <span id="create-authz-using-p-o-s-t-404-schema"></span> Schema

### <span id="delete-authz-using-d-e-l-e-t-e"></span> deleteAuthz (*deleteAuthzUsingDELETE*)

```
DELETE /rest/lti/authz/{id}
```

#### Produces
  * */*

#### Parameters

| Name | Source | Type | Go type | Separator | Required | Default | Description |
|------|--------|------|---------|-----------| :------: |---------|-------------|
| id | `path` | int64 (formatted integer) | `int64` |  | ✓ |  | id |

#### All responses
| Code | Status | Description | Has headers | Schema |
|------|--------|-------------|:-----------:|--------|
| [200](#delete-authz-using-d-e-l-e-t-e-200) | OK | OK |  | [schema](#delete-authz-using-d-e-l-e-t-e-200-schema) |
| [204](#delete-authz-using-d-e-l-e-t-e-204) | No Content | No Content |  | [schema](#delete-authz-using-d-e-l-e-t-e-204-schema) |
| [401](#delete-authz-using-d-e-l-e-t-e-401) | Unauthorized | Unauthorized |  | [schema](#delete-authz-using-d-e-l-e-t-e-401-schema) |
| [403](#delete-authz-using-d-e-l-e-t-e-403) | Forbidden | Forbidden |  | [schema](#delete-authz-using-d-e-l-e-t-e-403-schema) |

#### Responses


##### <span id="delete-authz-using-d-e-l-e-t-e-200"></span> 200 - OK
Status: OK

###### <span id="delete-authz-using-d-e-l-e-t-e-200-schema"></span> Schema
   
  



##### <span id="delete-authz-using-d-e-l-e-t-e-204"></span> 204 - No Content
Status: No Content

###### <span id="delete-authz-using-d-e-l-e-t-e-204-schema"></span> Schema

##### <span id="delete-authz-using-d-e-l-e-t-e-401"></span> 401 - Unauthorized
Status: Unauthorized

###### <span id="delete-authz-using-d-e-l-e-t-e-401-schema"></span> Schema

##### <span id="delete-authz-using-d-e-l-e-t-e-403"></span> 403 - Forbidden
Status: Forbidden

###### <span id="delete-authz-using-d-e-l-e-t-e-403-schema"></span> Schema

### <span id="find-by-id-using-g-e-t"></span> findById (*findByIdUsingGET*)

```
GET /rest/lti/authz/{id}
```

#### Produces
  * */*

#### Parameters

| Name | Source | Type | Go type | Separator | Required | Default | Description |
|------|--------|------|---------|-----------| :------: |---------|-------------|
| id | `path` | int64 (formatted integer) | `int64` |  | ✓ |  | id |

#### All responses
| Code | Status | Description | Has headers | Schema |
|------|--------|-------------|:-----------:|--------|
| [200](#find-by-id-using-g-e-t-200) | OK | OK |  | [schema](#find-by-id-using-g-e-t-200-schema) |
| [401](#find-by-id-using-g-e-t-401) | Unauthorized | Unauthorized |  | [schema](#find-by-id-using-g-e-t-401-schema) |
| [403](#find-by-id-using-g-e-t-403) | Forbidden | Forbidden |  | [schema](#find-by-id-using-g-e-t-403-schema) |
| [404](#find-by-id-using-g-e-t-404) | Not Found | Not Found |  | [schema](#find-by-id-using-g-e-t-404-schema) |

#### Responses


##### <span id="find-by-id-using-g-e-t-200"></span> 200 - OK
Status: OK

###### <span id="find-by-id-using-g-e-t-200-schema"></span> Schema
   
  

[LmsLtiAuthz](#lms-lti-authz)

##### <span id="find-by-id-using-g-e-t-401"></span> 401 - Unauthorized
Status: Unauthorized

###### <span id="find-by-id-using-g-e-t-401-schema"></span> Schema

##### <span id="find-by-id-using-g-e-t-403"></span> 403 - Forbidden
Status: Forbidden

###### <span id="find-by-id-using-g-e-t-403-schema"></span> Schema

##### <span id="find-by-id-using-g-e-t-404"></span> 404 - Not Found
Status: Not Found

###### <span id="find-by-id-using-g-e-t-404-schema"></span> Schema

### <span id="find-by-key-context-active-using-g-e-t"></span> findByKeyContextActive (*findByKeyContextActiveUsingGET*)

```
GET /rest/lti/authz
```

#### Produces
  * */*

#### Parameters

| Name | Source | Type | Go type | Separator | Required | Default | Description |
|------|--------|------|---------|-----------| :------: |---------|-------------|
| consumerKey | `query` | string | `string` |  | ✓ |  | consumerKey |
| context | `query` | string | `string` |  | ✓ |  | context |

#### All responses
| Code | Status | Description | Has headers | Schema |
|------|--------|-------------|:-----------:|--------|
| [200](#find-by-key-context-active-using-g-e-t-200) | OK | OK |  | [schema](#find-by-key-context-active-using-g-e-t-200-schema) |
| [401](#find-by-key-context-active-using-g-e-t-401) | Unauthorized | Unauthorized |  | [schema](#find-by-key-context-active-using-g-e-t-401-schema) |
| [403](#find-by-key-context-active-using-g-e-t-403) | Forbidden | Forbidden |  | [schema](#find-by-key-context-active-using-g-e-t-403-schema) |
| [404](#find-by-key-context-active-using-g-e-t-404) | Not Found | Not Found |  | [schema](#find-by-key-context-active-using-g-e-t-404-schema) |

#### Responses


##### <span id="find-by-key-context-active-using-g-e-t-200"></span> 200 - OK
Status: OK

###### <span id="find-by-key-context-active-using-g-e-t-200-schema"></span> Schema
   
  

[LmsLtiAuthz](#lms-lti-authz)

##### <span id="find-by-key-context-active-using-g-e-t-401"></span> 401 - Unauthorized
Status: Unauthorized

###### <span id="find-by-key-context-active-using-g-e-t-401-schema"></span> Schema

##### <span id="find-by-key-context-active-using-g-e-t-403"></span> 403 - Forbidden
Status: Forbidden

###### <span id="find-by-key-context-active-using-g-e-t-403-schema"></span> Schema

##### <span id="find-by-key-context-active-using-g-e-t-404"></span> 404 - Not Found
Status: Not Found

###### <span id="find-by-key-context-active-using-g-e-t-404-schema"></span> Schema

### <span id="get-authzs-using-g-e-t"></span> getAuthzs (*getAuthzsUsingGET*)

```
GET /rest/lti/authz/all
```

#### Produces
  * */*

#### Parameters

| Name | Source | Type | Go type | Separator | Required | Default | Description |
|------|--------|------|---------|-----------| :------: |---------|-------------|
| includeSecrets | `query` | boolean | `bool` |  |  |  | includeSecrets |

#### All responses
| Code | Status | Description | Has headers | Schema |
|------|--------|-------------|:-----------:|--------|
| [200](#get-authzs-using-g-e-t-200) | OK | OK |  | [schema](#get-authzs-using-g-e-t-200-schema) |
| [401](#get-authzs-using-g-e-t-401) | Unauthorized | Unauthorized |  | [schema](#get-authzs-using-g-e-t-401-schema) |
| [403](#get-authzs-using-g-e-t-403) | Forbidden | Forbidden |  | [schema](#get-authzs-using-g-e-t-403-schema) |
| [404](#get-authzs-using-g-e-t-404) | Not Found | Not Found |  | [schema](#get-authzs-using-g-e-t-404-schema) |

#### Responses


##### <span id="get-authzs-using-g-e-t-200"></span> 200 - OK
Status: OK

###### <span id="get-authzs-using-g-e-t-200-schema"></span> Schema
   
  

[][LmsLtiAuthz](#lms-lti-authz)

##### <span id="get-authzs-using-g-e-t-401"></span> 401 - Unauthorized
Status: Unauthorized

###### <span id="get-authzs-using-g-e-t-401-schema"></span> Schema

##### <span id="get-authzs-using-g-e-t-403"></span> 403 - Forbidden
Status: Forbidden

###### <span id="get-authzs-using-g-e-t-403-schema"></span> Schema

##### <span id="get-authzs-using-g-e-t-404"></span> 404 - Not Found
Status: Not Found

###### <span id="get-authzs-using-g-e-t-404-schema"></span> Schema

### <span id="update-authz-using-p-u-t"></span> updateAuthz (*updateAuthzUsingPUT*)

```
PUT /rest/lti/authz/{id}
```

#### Consumes
  * application/json

#### Produces
  * */*

#### Parameters

| Name | Source | Type | Go type | Separator | Required | Default | Description |
|------|--------|------|---------|-----------| :------: |---------|-------------|
| id | `path` | int64 (formatted integer) | `int64` |  | ✓ |  | id |
| lmsLtiAuthz | `body` | [LmsLtiAuthz](#lms-lti-authz) | `models.LmsLtiAuthz` | | ✓ | | lmsLtiAuthz |

#### All responses
| Code | Status | Description | Has headers | Schema |
|------|--------|-------------|:-----------:|--------|
| [200](#update-authz-using-p-u-t-200) | OK | OK |  | [schema](#update-authz-using-p-u-t-200-schema) |
| [201](#update-authz-using-p-u-t-201) | Created | Created |  | [schema](#update-authz-using-p-u-t-201-schema) |
| [401](#update-authz-using-p-u-t-401) | Unauthorized | Unauthorized |  | [schema](#update-authz-using-p-u-t-401-schema) |
| [403](#update-authz-using-p-u-t-403) | Forbidden | Forbidden |  | [schema](#update-authz-using-p-u-t-403-schema) |
| [404](#update-authz-using-p-u-t-404) | Not Found | Not Found |  | [schema](#update-authz-using-p-u-t-404-schema) |

#### Responses


##### <span id="update-authz-using-p-u-t-200"></span> 200 - OK
Status: OK

###### <span id="update-authz-using-p-u-t-200-schema"></span> Schema
   
  

[LmsLtiAuthz](#lms-lti-authz)

##### <span id="update-authz-using-p-u-t-201"></span> 201 - Created
Status: Created

###### <span id="update-authz-using-p-u-t-201-schema"></span> Schema

##### <span id="update-authz-using-p-u-t-401"></span> 401 - Unauthorized
Status: Unauthorized

###### <span id="update-authz-using-p-u-t-401-schema"></span> Schema

##### <span id="update-authz-using-p-u-t-403"></span> 403 - Forbidden
Status: Forbidden

###### <span id="update-authz-using-p-u-t-403-schema"></span> Schema

##### <span id="update-authz-using-p-u-t-404"></span> 404 - Not Found
Status: Not Found

###### <span id="update-authz-using-p-u-t-404-schema"></span> Schema

## Models

### <span id="lms-lti-authz"></span> LmsLtiAuthz


  



**Properties**

| Name | Type | Go type | Required | Default | Description | Example |
|------|------|---------|:--------:| ------- |-------------|---------|
| active | boolean| `bool` |  | |  |  |
| consumerKey | string| `string` |  | |  |  |
| context | string| `string` |  | |  |  |
| created | date-time (formatted string)| `strfmt.DateTime` |  | |  |  |
| ltiAuthzId | int64 (formatted integer)| `int64` |  | |  |  |
| modified | date-time (formatted string)| `strfmt.DateTime` |  | |  |  |
| secret | string| `string` |  | |  |  |
