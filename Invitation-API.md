
### Invitation (to Ribose)

#### Creating

*Request*

```
(Refer to Invitation (to connection))
```

*Response*

(Refer to Invitation (to connection))


### Invitation (to connection)

#### Deleting (Cancelling, only valid from inviter)

*Request*

```
DELETE /invitations/to_connection/:invitation_id
```
No params needed

*Response*

* 200
  * json
{}
* 422
invalid object
* 403
no permission

#### Accepting (only valid from invitee)

*Request*

```
PUT /invitations/to_connection/:invitation_id
```
* `invitation[state]`	1

*Response*

* 200
  * json
    * id
ID of invitation
    * email
Null / String of invitee email
    * body
Null / String of Invitation body message
    * created_at
DatetimeString of invitation creation
    * state
Int - 0 = Pending, 1 = Accepted, 2 = Rejected, 3 = Maybe, 100 = Invalid
    * type
String. "Invitation::ToConnection"
    * updated_at
DatetimeString of invitation update
    * invitee
      * id
UUID of invitee ID
      * connected
Bool. 'true'
      * name
String of invitee's User display name
      * mutual_spaces
Array of mutual Space ID Strings
    * inviter
Refer to (invitee) above
* 422
invalid object
* 403
no permission

#### Rejecting (only valid from invitee)

*Request*

```
PUT /invitations/to_connection/:invitation_id
```
* `invitation[state]`	2

*Response*

refer to Accepting

#### Retrieving

*Request*

```
GET /invitations/to_connection
```
* `view`	String of which view to retrieve. In this case, has to be "received"
* `length`	Int of how many objects to return (default = 10)
* `start`	Int of pagination starting point (default = 0)

*Response*

* 200
  * json
    * requested_at
Int token representing a timestamp of this request
    * rejected_ids
Array of ID of rejected invitations
    * total
Int of total number of objects
    * indices
Hash of Int => Invitation ID, for pagination purposes
    * objects
      * key
Int-index
      * value
        * id
ID of invitation
        * email
Null / String of invitee email
        * body
Null / String of Invitation body message
        * created_at
DatetimeString of invitation creation
        * state
Int - 0 = Pending, 1 = Accepted, 2 = Rejected, 3 = Maybe, 100 = Invalid
        * type
String. "Invitation::ToConnection"
        * updated_at
DatetimeString of invitation update
        * invitee
          * id
UUID of invitee ID
          * connected
Bool. 'true'
          * name
String of invitee's User display name
          * mutual_spaces
Array of mutual Space ID Strings
        * inviter
Refer to (invitee) above
* 422
invalid object
* 403
no permission

#### Creating

*Request*

```
POST /invitations/to_connection/mass_create
```
* `invitation[emails][]`	Array of emails
* `invitation[body]`	Body of invitation message to the invitee

*Response*

* 200
  * json
    * invitations
      * success
        * emails
          * email
            * id
ID of invitation
            * email
Null / String of invitee email
            * body
Null / String of invitation message
            * created_at
DatetimeString of invitation creation
            * state
            * type
Invitation::ToIndigo (if new user) | Invitation::ToConnection
            * updated_at
DatetimeString of last invitation update
            * inviter
              * id
UUID of inviter ID
              * connected
Boolean (always true)
              * name
String of inviter name
              * mutual_spaces
Array of mutual Space IDs
        * user_ids
          * user_id
Same as (email) above
      * errors
        * emails
          * email
Array of error Strings
        * user_ids
          * user_id
Same as (email) above
* 422
invalid object
* 403
no permission


### Invitation (to Space)

#### Deleting (Cancelling) (only valid from inviter)

*Request*

```
DELETE /invitations/to_space/:invitation_id
```
No params needed

*Response*

* 200
  * json
{}
* 422
invalid object
* 403
no permission

#### Accepting

*Request*

```
PUT /invitations/to_space/:invitation_id
```
* `invitation[state]`	1

*Response*

* 200
  * json
    * to_space
      * id
ID of invitation
      * email
Null / String of invitee email
      * body
Null / String of Invitation body message
      * created_at
DatetimeString of invitation creation
      * state
Int - 0 = Pending, 1 = Accepted, 2 = Rejected, 3 = Maybe, 100 = Invalid
      * role_id
ID of Space role
      * type
String. "Invitation::ToSpace"
      * updated_at
DatetimeString of invitation update
      * inviter
        * id
UUID of inviter (actually current user's)
        * connected
Boolean (always true)
        * name
String of current user's name
        * mutual_spaces
Array of current user's Space IDs
      * space
        * id
UUID of Space
        * name
String of Space name
        * members_count
Integer of how many members it contains
      * invitee
        * id
UUID of invitee
        * connected
Boolean (always true)
        * name
String of inviter name
        * mutual_spaces
Array of mutual Space IDs
* 422
invalid object
* 403
no permission

#### Resending (time throttled, per 24hr) (only applicable to invitations sent to non-member emails) (only valid from inviter)

*Request*

```
POST /invitations/to_new_member/:invitation_id/resend
```
(none)

*Response*

* 200
  * json
    * success
* 422
  * json
    * error_message
      * String of error message
      * E.g.  Relax. You'll be able to resend the invitation 24 hours after your previous attempt.

#### Updating pre-assigned role (only valid from inviter)

*Request*

```
PUT /invitations/to_space/:invitation_id
```
* `invitation[role_id]`	ID of Space Role

*Response*

* 200
  * json
refer to Accepting above

#### Rejecting (aka Ignoring) (only valid from invitee)

*Request*

```
PUT /invitations/to_space/:invitation_id
```
* `invitation[state]`	2

*Response*

refer to Accepting

#### Retrieving

*Request*

```
GET /invitations/to_space
```
* `view`	String of which view to retrieve. In this case, has to be "received"
* `length`	Int of how many objects to return (default = 10)
* `start`	Int of pagination starting point (default = 0)
* `s`	String (caching use. leave as empty string for now)

*Response*

* 200
  * json
    * requested_at
Int token representing a timestamp of this request
    * total
Int of total number of objects
    * indices
Hash of Int => Invitation ID, for pagination purposes
    * objects
      * key
Int-index
      * value
        * id
ID of invitation
        * email
Null / String of invitee email
        * body
Null / String of Invitation body message
        * created_at
DatetimeString of invitation creation
        * state
Int - 0 = Pending, 1 = Accepted, 2 = Rejected, 3 = Maybe, 100 = Invalid
        * type
String. "Invitation::ToSpace"
        * updated_at
DatetimeString of invitation update
        * inviter
          * id
UUID of inviter (actually current user's)
          * connected
Boolean (always true)
          * name
String of current user's name
          * mutual_spaces
Array of current user's Space IDs
        * space
          * id
UUID of Space
          * name
String of Space name
          * members_count
Integer of how many members it contains
        * invitee
          * id
UUID of invitee
          * connected
Boolean (always true)
          * name
String of inviter name
          * mutual_spaces
Array of mutual Space IDs
* 422
invalid object
* 403
no permission

#### Mass creating

*Request*

```
POST /spaces/:space_id/invitations/to_space/mass_create
```
* `invitation[emails]`	Array of invitee emails
* `invitation[user_ids]`	Array of invitee users
* `invitation[role_ids]`	Map from email / user ID to Space Role ID
* `invitation[space_id]`	UUID of Space (same as :space_id)
* `invitation[body]`	Body of invitation message to the invitee

*Response*

* 200
  * json
    * invitations
      * success
        * emails
          * email
            * id
ID of invitation
            * email
Null / String of invitee email
            * body
Null / String of invitation message
            * created_at
DatetimeString of invitation creation
            * state
            * type
Invitation::ToIndigo (if new user) | Invitation::ToSpace
            * updated_at
DatetimeString of last invitation update
            * inviter
              * id
UUID of inviter ID
              * connected
Boolean (always true)
              * name
String of inviter name
              * mutual_spaces
Array of mutual Space IDs
        * user_ids
          * user_id
Same as (email) above
      * errors
        * emails
          * email
Array of error Strings
        * user_ids
          * user_id
Same as (email) above

#### Creating

*Request*

```
POST /invitations/to_space
```
* `invitation[state]`	0
* `invitation[type]`	Invitation::ToSpace
* `invitation[space_id]`	UUID of Space
* `invitation[body]`	Body of invitation message to the invitee
* `invitation[invitee_id]`	UUID of invitee

*Response*

* 200
  * json
    * to_space
      * id
Integer of invitation object ID
      * email
Null / String of invitee email
      * body
Null / String of invitation message
      * created_at
DatetimeString of invitation creation
      * state
      * type
Invitation::ToSpace
      * updated_at
DatetimeString of last invitation update
      * inviter
        * id
UUID of inviter (actually current user's)
        * connected
Boolean (always true)
        * name
String of current user's name
        * mutual_spaces
Array of current user's Space IDs
      * space
        * id
UUID of Space
        * name
String of Space name
        * members_count
Integer of how many members it contains
      * invitee
        * id
UUID of invitee
        * connected
Boolean (always true)
        * name
String of inviter name
        * mutual_spaces
Array of mutual Space IDs
* 422
invalid object
* 403
no permission


### Join Space Request

#### Accepting (only valid from invitee)

*Request*

```
PUT /invitations/join_space_request/:invitation_id
```
* `invitation[state]`	1

*Response*

* 200
  * json
    * join_space_request
      * id
ID of invitation
      * email
Null / String of invitee email
      * body
Null / String of Invitation body message
      * created_at
DatetimeString of invitation creation
      * state
Int - 0 = Pending, 1 = Accepted, 2 = Rejected, 3 = Maybe, 100 = Invalid
      * role_id
ID of Space role
      * type
String. "Invitation::JoinSpaceRequest"
      * updated_at
DatetimeString of invitation update
      * invitee
        * id
UUID of inviter (actually current user's)
        * connected
Boolean (always true)
        * name
String of current user's name
        * mutual_spaces
Array of current user's Space IDs
      * space
        * id
UUID of Space
        * name
String of Space name
        * members_count
Integer of how many members it contains
      * inviter
        * id
UUID of invitee
        * connected
Boolean (always true)
        * name
String of inviter name
        * mutual_spaces
Array of mutual Space IDs
* 422
invalid object
* 403
no permission

#### Updating pre-assigned role (only valid from inviter)

*Request*

```
PUT /invitations/join_space_request/:invitation_id
```
* `invitation[role_id]`	ID of Space Role

*Response*

* 200
  * json
refer to Accepting above

#### Rejecting (aka Ignoring)

*Request*

```
PUT /invitations/join_space_request/:invitation_id
```
* `invitation[state]`	2

*Response*

refer to Accepting

#### Retrieving

*Request*

```
GET /invitations/join_space_request
```
* `view`	String of which view to retrieve. In this case, has to be "received"
* `length`	Int of how many objects to return (default = 10)
* `start`	Int of pagination starting point (default = 0)
* `s`	String (caching use. leave as empty string for now)

*Response*

* 200
  * json
    * requested_at
Int token representing a timestamp of this request
    * total
Int of total number of objects
    * indices
Hash of Int => Invitation ID, for pagination purposes
    * objects
      * key
Int-index
      * value
        * id
ID of invitation
        * email
Null / String of invitee email
        * body
Null / String of Invitation body message
        * created_at
DatetimeString of invitation creation
        * state
Int - 0 = Pending, 1 = Accepted, 2 = Rejected, 3 = Maybe, 100 = Invalid
        * type
String. "Invitation::JoinSpaceRequest"
        * updated_at
DatetimeString of invitation update
        * inviter
          * id
UUID of inviter (actually current user's)
          * connected
Boolean (always true)
          * name
String of current user's name
          * mutual_spaces
Array of current user's Space IDs
        * space
          * id
UUID of Space
          * name
String of Space name
          * members_count
Integer of how many members it contains
        * invitee
          * id
UUID of invitee
          * connected
Boolean (always true)
          * name
String of inviter name
          * mutual_spaces
Array of mutual Space IDs
* 422
invalid object
* 403
no permission

#### Creating

*Request*

```
POST /invitations/join_space_request
```
* `invitation[state]`	0
* `invitation[type]`	Invitation::JoinSpaceRequest
* `invitation[space_id]`	UUID of Space
* `invitation[body]`	String of request message (only useful for non-auto-accepting Spaces)

*Response*

* 200
  * json
    * join_space_request
      * id
ID of invitation
      * email
      * body
Null / String of Request body message
      * created_at
DatetimeString of invitation creation
      * state
1 if auto-accepted, 0 if approval required
      * type
Invitation::JoinSpaceRequest
      * updated_at
DatetimeString of last invitation update
      * inviter
        * id
UUID of current user
        * connected
Boolean (always true)
        * name
String of current user's name
        * mutual_spaces
Array of current user's Space IDs
      * space
        * id
UUID of Space
        * name
String of Space name
        * members_count
Integer of how many members it contains
* 422
invalid object
* 403
no permission


