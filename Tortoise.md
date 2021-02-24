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

Tortoise ORM is an easy-to-use asyncio ORM (Object Relational Mapper) inspired by Django.

Tortoise ORM was build with relations in mind and admiration for the excellent and popular Django ORM. It’s engraved in it’s design that you are working not with just tables, you work with relational data.

An understanding of the [tortoise-orm](https://tortoise-orm.readthedocs.io/en/latest/index.html) is absolutely critical for getting the most out of amyrose. This is because this library relies on tortoise for all database interactions. For example:

Any custom behavior such as creating and updating accounts is accomplished using the orm.

```python
@app.post('/api/account')
@requires_role('Admin')
async def on_account_post(request):
    form = request.form
    account = await Account().create(email=form.get('email'), username=form.get('username'),
                                     disabled=form.get('disabled'), verified=True,
                                     password=hash_password(form.get('password')))
    response = json('Account successfully created!', {
        'uid': str(account.uid),
        'date-created': datetime_to_str(account.date_created),
        'date-updated': datetime_to_str(account.date_updated),
        'email': account.email,
        'username': account.username,
        'disabled': account.disabled
    })
    return response
```

```python
@app.delete('/api/profile')
@requires_authentication()
async def on_profile_delete(request):
    client = await Account().get_client(request)
    client.deleted = True
    await client.save(update_fields=['deleted'])
    response = json('Account deleted!', {
        'uid': str(client.uid),
        'email': client.email,
        'username': client.username,
    })
    return response
```