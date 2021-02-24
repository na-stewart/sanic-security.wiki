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




