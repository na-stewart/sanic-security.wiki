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
<br>

Configuring amyrose is mentioned in the README, but this page will contain more in depth information on the configuration process and what each field means.

First you have to create a rose.ini file, and you may populate it with example data:

```ini
[ROSE]
secret=05jF8cSMAdjlXcXeS2ZJ
captcha_fonts=raleway.regular.ttf

[TORTOISE]
username=admin
password=8KjLQtVKTCtItAi
endpoint=amyrose.cbwyreqgyzf6b.us-west-1.rds.amazonaws.com
schema=amyrose
models=amyrose.core.models
generate=true

[TWILIO]
from=+12058469963
token=1bcioi878ygO8fi766Fb34750e82a5ab
sid=AC6156Jg67OOYe75c26dgtoTICifIe51cbf

[SMTP]
host=smtp.gmail.com
port=465
from=test@gmail.com
username=test@gmail.com
password=wfrfouwiurhwlnj
tls=true
start_tls=false
```

### ROSE

`secret` is a key used to encrypt and decrypt session tokens, this value must be changed or you will be in danger of an account breach.

`captcha_fonts` is a list of paths to font files. This field can be deleted from the configuration if you plan on using the default captcha. Using the default font is not recommended as it is difficult to read even for humans. In the example data, raleway.regular.ttf is in the project root. However if it were in lets say in the resources directory, the path may look like resources/captcha/raleway.regular.ttf. You can seperate the font file paths via a comma.

### TORTOISE

This section of configures the tortoise-orm. A majority of these fields should be pretty self explanatory. 

`models` is a list of python files that contain database models. You will need to add your own models to the list. For example: amyrose.core.models, yourpackage.core.models.

`generate` specifies if tortoise-orm should generate tables in the database.

### TWILIO
This section configures TWILIO, the service amyrose uses to send text messages containing a verification code.

`from` is a phone number that TWILIO provides you to send text messages from.

`token` is a secret key that TWILIO provides.

`sid` is a security identifier that TWILIO provides.

All of this information can be obtained when registering on [TWILIO](https://www.twilio.com/).

### SMTP
This section configures SMTP, the protocol amyrose uses to emails containing a verification code.

`host` The smtp server host.

`port` The smtp server port.

`from` The address an email is being sent from.

`username` the smtp server access username.

`password` the smtp server access password.

`tls` If an SMTP server supports direct connection via TLS/SSL, set this true.

`start_tls` Many SMTP servers support the STARTTLS extension over port 587. When using STARTTLS, the initial connection is made over plaintext, and after connecting a STARTTLS command is sent, which initiates the upgrade to a secure connection. To connect to a server that uses STARTTLS, set this true.

Both tls and start_tls cannot be true. Either both can be false or one can be true. Ignoring this warning will result in errors.