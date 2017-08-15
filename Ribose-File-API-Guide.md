# Ribose File API Guide

This guide reflects our current web API at [ribose.com](https://www.ribose.com).

## Notes

* Most of the endpoints are RESTful.
* As of now, endpoints are not versioned. This may change in the future.

## Response of File Attributes

Unless specified otherwise, the **file attributes** should look like the attributes listed below:

* `allow_create`:Boolean - the permission of User to create a file
* `allow_delete`:Boolean - the permission of User to delete a file
* `allow_download`:Boolean - the permission of User to download a file
* `allow_edit`:Boolean - the permission of User to edit a file
* `allow_update`:Boolean - the permission of User to update a file
* `author`:String - the name of User
* `content_size`:Integer - the content size of the file
* `content_type`:String - the content type of the file
* `created_at`:DateTime - of when the file created
* `current_version_id`:Integer - the current version id of the version of the file
* `description`:String - the description of the file
* `id`:Integer - the id of the file
* `name`:String - the name of the file
* `tag_list`:Array - the list of tags
* `updated_at`:DateTime - of when the file updated
* `version`:Integer - the version number of the array of the file versions
* `versions`:Array - the array of the file version objects with attributes:
  * `author`:String - the name of the author
  * `content_size`:Integer - the content size of the file version
  * `content_type`:String - the content type of the file version
  * `created_at`:DateTime of when the file version created
  * `current_version_id`:Integer - the current version id of the version of the file
  * `description`: String - the description of the file version
  * `file_info_id`:Integer - the version id of the version of the file
  * `icon_path`:String - the path of the thumbnail of the file version
  * `name`:String - the name of the file version
  * `position`:Integer - the number of the order in position of the file version
  * `updated_at`:DateTime - of when the file version updated
  * `version`:Integer - the version number of the file version

## End-points of File App

### Upload a file

#### Request

**URL**

```
/spaces/:id/file/files/upload
```

**Methods**

`POST`

**Parameters**

*Required:*

* `id`:String - UUID of Space
* `file_info[attachment][]`:ArrayOfFile - the array of files will be uploaded

*Optional:*

* `file_info[description]`:String - the description of a file
* `file_info[tag_list]`:String - list of tags separated by commas

#### Success Response

**Code**

200 OK

**Content**

This returns a hash of file in json format, containing the following attributes:

* `attachment`:Hash -  the file attributes


#### Error Response

**Code**

422 Unprocessable Entity

**Content**

* `attachment_errors`:String - the error message



### List files

#### Request

**URL**

```
/spaces/:id/file/files
```

**Methods**

`GET`

**Parameters**

*Required:*

* `id`:String - UUID of Space

*Optional:*

* `order_by`:String - the sorting order of the files
  * `name|size|date|author|file_type`, default: **date**
* `direction`: - the sorting direction of the files
  * `asc|desc`, default: **desc**
* `start`:Integer - the starting index of file collection
  * default: **0**
* `length`:Integer - the maximum size of file collection
  * default: **100**


#### Response

**Code**

200 OK

**Content**

This returns a hash of file indices and an array of objects of files, containing the following attributes:

* `total`:Integer - total number of files
* `indices`:Hash - the hash of index-file_id
* `objects`:Array - the array of the file attributes
* `tags`:Hash - the hash of tags
  * `all_tags`:Array - the array of all tags in space
  * `related_tags`:Array - the array of tags related to current file
  * `selected_tags`:Array - the array of the selected tags
* `recent_activity`:Array - the array of recent activities of files
  * `date`:DateTime - the date of the activities in format "%A, %B %d, %Y"
  * `links`:Array - the array of recent updated files inside the grouped date
    * `id`:Integer - the id of the file
    * `name`:String - the name of the file
    * `path`:String - the relative path of the link of the file
* `permissions`:Hash - the hash of the permission of the user
  * `allow_create`:Boolean - the permission of User to create a file
  * `allow_delete`:Boolean - the permission of User to delete a file
  * `allow_download`:Boolean - the permission of User to download a file
  * `allow_edit`:Boolean - the permission of User to edit a file
  * `allow_mass_actions`:Boolean - the permission of User to perform mass action on files



### Show a file

#### Request

**URL**

```
/spaces/:id/file/files/:file_id
```

**Methods**

`GET`

**Parameters**

*Required:*

* `id`:String - UUID of Space
* `file_id`:String - ID of a file

*Optional:*

* `format`:String - format of the response
  * `json|html`

#### Response

**Code**

200 OK

**Content**

This returns a hash of file indices and an array of objects of files, containing the following attributes:

*JSON:*

* `file`:Hash - the file attributes

*HTML:*

* Redirects to download link of the file



### Update a file

#### Request

**URL**

```
/spaces/:id/file/files/:file_id
```

**Methods**

`PUT`

**Parameters**

*Required:*

* `id`:String - UUID of Space
* `file_id`:String - ID of a file

*Optional:*

* `file_info[name]`:String - ID of a file
* `file_info[description]`:String - the description of a file
* `file_info[tag_list]`:String - list of tags separated by commas

#### Response

**Code**

200 OK

**Content**

This returns a hash of file attributes, tags of files and recent activities of files, containing the following attributes:

* `file`:Hash - the file attributes
* `tags`:Hash - the hash of tags
  * `all_tags`:Array - the array of all tags in space
  * `related_tags`:Array - the array of tags related to current file
  * `selected_tags`:Array - the array of the selected tags
* `recent_activity`:Array - the array of recent activities of files
  * `date`:DateTime - the date of the activities in format "%A, %B %d, %Y"
  * `links`:Array - the array of recent updated files inside the grouped date
    * `id`:Integer - the id of the file
    * `name`:String - the name of the file
    * `path`:String - the relative path of the link of the file

#### Error Response

**Code**

422 Unprocessable Entity

**Content**

* Hash - the hash of errors



### Delete a file

#### Request

**URL**

```
/spaces/:id/file/files/:file_id
```

**Methods**

`DELETE`

**Parameters**

*Required:*

* `id`:String - UUID of Space
* `file_id`:String - ID of a file or multiple IDs separated by commas

*Optional:*

* No optional parameters

#### Response

**Code**

200 OK

**Content**

This returns a hash of statistics of deleting the files, containing the following attributes:

* `message`:Hash - the statistics of the action
  * `records_name`:String - the name of record
  * `action_name`:String - the name of action
  * `ok_count`:Integer - the number of succeed files, shown only when trying to delete more than 1 file
  * `total_count`:Integer - the number of total files, shown only when there is files failed to deleted



### Get a file icon

#### Request

**URL**

```
/spaces/:id/file/files/:file_id/icon
```

**Methods**

`GET`

**Parameters**

*Required:*

* `id`:String - UUID of Space
* `file_id`:String - ID of a file

*Optional:*

* No optional parameters

#### Response

**Code**

200 OK

**Content**

This returns a hash of the file icon, containing the following attributes:

* `icon_processed`:Boolean - the file icon has been processed or not
* `icon_path`:String - the path of the file icon



### Download a file

#### Request

**URL**

```
/spaces/:id/file/files/:file_id/download
```

**Methods**

`GET`

**Parameters**

*Required:*

* `id`:String - UUID of Space
* `file_id`:String - ID of a file or files separated by commas

*Optional:*

* No optional parameters

#### Response

**Code**

200 OK

**Content**

Redirects to download link of the selected files


### Show a file version

#### Request

**URL**

```
/spaces/:id/file/files/:file_id/versions/:file_version_id
```

**Methods**

`GET`

**Parameters**

*Required:*

* `id`:String - UUID of Space
* `file_id`:String - ID of a file
* `file_version_id`:String - ID of a file version

*Optional:*

* No optional parameters

#### Response

**Code**

200 OK

**Content**

Redirects to download link of the version of the file



### Upload a file version

#### Request

**URL**

```
/spaces/:id/file/files/:file_id/versions/upload
```

**Methods**

`POST`

**Parameters**

*Required:*

* `id`:String - UUID of Space
* `file_id`:String - ID of a file
* `file_info_version[attachment]`:File - the file version will be uploaded

*Optional:*

* `file_info_version[description]`:String - the description of a file version

#### Success Response

**Code**

200 OK

**Content**

This returns a hash of file version in json format, containing the following attributes:

* `attachment`:Hash -  the file version attributes including:
  * `author`:String - the name of the author
  * `content_size`:Integer - the content size of the file version
  * `content_type`:String - the content type of the file version
  * `created_at`:DateTime of when the file version created
  * `current_version_id`:Integer - the current version id of the version of the file
  * `description`: String - the description of the file version
  * `file_info_id`:Integer - the version id of the version of the file
  * `icon_path`:String - the path of the thumbnail of the file version
  * `name`:String - the name of the file version
  * `position`:Integer - the number of the order in position of the file version
  * `updated_at`:DateTime - of when the file version updated
  * `version`:Integer - the version number of the file version

#### Error Response

**Code**

422 Unprocessable Entity

**Content**

* `attachment_errors`:String - the error message



### Revert a file version

Set the file version as current version of file

#### Request

**URL**

```
/spaces/:id/file/files/:file_id/versions/:file_version_id/revert
```

**Methods**

`GET|PUT`

**Parameters**

*Required:*

* `id`:String - UUID of Space
* `file_id`:String - ID of a file
* `file_version_id`:String - ID of a file version

*Optional:*

* No optional parameters

#### Response

**Code**

200 OK

**Content**

This returns a hash of file in json format with the new order of versions, containing the following attributes:

* Hash -  the file attributes
