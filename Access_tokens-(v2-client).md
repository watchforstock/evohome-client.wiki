## Authentication & Authorization (access_tokens) with v2 client
There is a way to save & restore `access_token`s and `refresh_token`s without re-authenticating.

## Example
```python
# Evohome 2 example
from evohomeclient2 import EvohomeClient

c = EvohomeClient(username, password)

# Save these...
refresh_token = c.refresh_token 
access_token = c.access_token
access_token_expires = c.access_token_expires

c = None

# ...and restore later
d = EvohomeClient(username, password, refresh_token=refresh_token,
                  access_token=access_token, access_token_expires=access_token_expires)
```

For the v2 client, there are two things worth understanding.

### Authorization(`access_token`)
a) Whenever a call is made to Honeywell's servers (i.e. by using any **EvohomeClient2** method), the `access_token`, if provided, will be used rather than generating a new one.  This can happen without validating the user's credentials.

A new _authorization_ token will automatically be requested if the old one is invalid, and whenever it has expired. For this to happen, there needs to be a valid set of credentials identifying the user's account..

The code can handle an expired/null token, but not all (contrived) 'invalid' tokens (e.g. the the token = "hello", and it expires a month into the future) - such tokens may result in unpredictable behaviour.

### Authentication
b) Whenever a new access token is needed (i.e. re-_authentication_), if a `refresh_token` is provided, it will be used in preference to any user credentials (I believe this doesn't count against an API limit). If that fails for any reason, the user credentials will be used instead (this counts).

Theory says (I haven't tested it) that you can supply a refresh token, and no username/password, and that would be OK.

Note the refresh token is refreshed every time a new access token is created.