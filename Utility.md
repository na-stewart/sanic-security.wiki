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

## Utils

`best_by(days)` Generated an expiration date by adding days to current date and time.

`is_expired(date_time)` Checks if the current date and time has passed the passed date_time.

`text_verification_code(account_phone, verification_code)` Sends verification code to an account's phone number.

`email_verification_code(account_email, verification_code)` Emails verification code to an account's email address.

`random_str(length)` Generated random string.

`request_ip(request)` Retrieves client ip address from request.

`hash_password(password)` Converts plain text into hashed text.

`str_to_list(string)` Converts string of list into a list.

## Lib

`send_sms(to, msg)` Sends text message to phone number via TWILIO.

`send_email(to, subj, msg, text_type)` Sends email to email address via smtp.

`tortoise_init()` Initializes tortoise, shouldn't be called directly as it is called in initialize_rose().




