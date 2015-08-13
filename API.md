#Instruktion

Django-ImmOrbit API is based on [django-rest-framework](http://www.django-rest-framework.org/) and can found in the Project on http://example.com/api

#Login

Every User get a token, you need the token to speak with the server. You can get the token with your username and password through

1. http://example.com/api-token-auth/
2. The obtain_auth_token view will return a JSON response when valid username and password fields are POSTed to the view using form data or JSON:
3. { 'token' : '9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b' }

example how it could work
http://www.toptal.com/web/cookie-free-authentication-with-json-web-tokens-an-example-in-laravel-and-angularjs