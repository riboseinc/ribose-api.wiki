### User creation

#### Checking email uniqueness (Skippable, but in the UI, has to be `true` before proceeding)

*Request*

```
GET /signup_validation/check_user_field_uniqueness
```
* `user[email]`	String of email

*Response*

* 200
`true` | `false`

#### Creating sign-up request

*Request*

```
POST /signup_requests
```
* `user[email]`	String of email

*Response*

* 200
(empty)  Check email for OTP
* 422
invalid object

#### Submitting sign-up details

*Request*

```
POST /signup.user
```
* `user[email]`	String of email
* `user[otp]`	String of OTP value from email
* `user[password]`	String of new user password

*Response*

* 201
  * json
    * id
ID of new user
    * name
String, name of inferred user name
* 422
invalid object