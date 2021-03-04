<p align="center">

  <h3 align="center">Amy Rose</h3>

  <p align="center">
    A powerful, simple, and async authentication and authorization library for Sanic.
    <br />
    <a href="https://github.com/sunset-developer/Amy-Rose/tree/master/examples">View Demo</a>
    ·
    <a href="https://github.com/sunset-developer/Amy-Rose/issues">Report Bug</a>
    ·
    <a href="https://github.com/sunset-developer/Amy-Rose/issues">Request Feature</a>
  </p>
</p>
<br>
<br>

## ErrorFactory

Easily raise or retrieve errors based off of variable values.

In order to check for errors in a amyrose model, initialize an error factory like such:

`Model.ErrorFactory(model)`


## BaseModel

The basemodel is what all other amyrose models derive from.

```python
id = fields.IntField(pk=True)
uid = fields.UUIDField(unique=True, default=uuid.uuid1, max_length=36)
parent_uid = fields.UUIDField(null=True, max_length=36)
date_created = fields.DatetimeField(auto_now_add=True)
date_updated = fields.DatetimeField(auto_now=True)
deleted = fields.BooleanField(default=False)
```
`get_client(request)` Retrieves a dict that can be easily serialized into a json.

`RoseError` Base error that all amyrose custom error's derive from.

`NotFoundError` Raised when attempting to find something that doesn't exists. For example, logging in with an email not on the database.

`DeletedError` Raised when an amyrose model is marked as deleted.

Deletion in amyrose works differently. Instead of deleting a row off the database and losing it forever, it is recommended to mark a model as deleted instead. This prevents the loss of data while also giving you the ability to filter it out of get requests.


## Account

```python
username = fields.CharField(max_length=45)
email = fields.CharField(unique=True, max_length=45)
phone = fields.CharField(unique=True, max_length=20, null=True)
password = fields.BinaryField()
disabled = fields.BooleanField(default=False)
verified = fields.BooleanField(default=False)
```

`get_client(request)` Retrieves client account.

`AccountError` Base account error that all account error's derive from.

`AccountExistError` Raised when an account in database with email already exists.

`InvalidEmailError` Raised when attempting to use an invalid email format.

`DisabledError` Raised when account is marked as disabled.

`IncorrectPasswordError` Raised when attempting to login with an incorrect password.

`UnverifiedError` Raised when account is not marked as verified.

## Session

The base model that all other session models derive from.

```python
expiration_date = fields.DatetimeField(default=best_by, null=True)
valid = fields.BooleanField(default=True)
ip = fields.CharField(max_length=16)
```

`cookie_name()` The name of the cookie that stores the session's jwt.

`encode(response, secure=True, same_site='lax')` Transforms session into jwt and then is stored in a cookie. 

`decode(request)` Decodes JWT token in cookie and transforms into session.

`decode_raw(request)` Decodes JWT token in cookie to dict.

`SessionError` Base session error that all session error's derive from.

`DecodeError` Raised when decoding JWT token led to an error.

`InvalidError` Raised when session is marked as invalid.

`ExpiredError` Raised when session is expired.

## Verification Session

```python
code = fields.CharField(max_length=7)
```

`VerificationAttemptError` Raised when verification code attempt is incorrect.

## Captcha Session

```python
captcha = fields.CharField(max_length=5)
attempts = fields.IntField(default=0, max_length=1)
```

`get_client_img(request)` Retrieves path to clients captcha image.

`IncorrectCaptchaError` Raised when captcha attempt is incorrect.

`MaximumAttemptsError` Raised when captcha session reaches maximum incorrect attempts. Attempt max is 5.

## Authentication Session

`UnknownLocationError` Raised when authentication session is being accessed from an unknown ip address.

`in_known_location(request)` Checks to see if any past authentication requests contain the request ip address. Prevents authentication cookie jacking.

## Role

```python
name = fields.CharField(max_length=45)
```

`InsufficientRoleError` Raised when an account does not have the required role for a certain action.


## Permission

```python
wildcard = fields.CharField(max_length=45)
```

`InsufficientPermissionError` Raised when an account does not have the required permissions for a certain action.








