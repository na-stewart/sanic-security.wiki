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

Any custom behavior such as creating and updating accounts is accomplished using the orm. Below are some examples of using amyrose with Tortoise.

Account Endpoints:

```python
@app.get('/api/account')
@requires_authentication()
async def on_account_get(request):
    accounts = [account.json() for account in await Account.filter(deleted=False).all()]
    response = json('Accounts retrieved!', accounts)
    return response


@app.post('/api/account')
@requires_authentication()
async def on_account_post(request):
    form = request.form
    account = await Account.create(email=form.get('email'), username=form.get('username'),
                                   disabled=form_to_bool(form.get('disabled')), verified=True,
                                   password=hash_password(form.get('password')))
    response = json('Account successfully created!', account.json())
    return response


@app.put('/api/account')
@requires_authentication()
async def on_account_put(request):
    form = request.form
    account = await Account.filter(uid=form.get('uid')).first()
    await update_account(account, form)
    response = json('Account successfully updated!', account.json())
    return response

@app.get('/api/account/donations')
async def on_account_donations_get(request):
    account = await Account.get_client(request)
    donations = [donation.json() for donation in await Donation.filter(parent_uid=account.uid, deleted=False)]
    response = json('Donations retrieved!', donations)
    return response

```

