Welcome to the church App APIs wiki!

## Login CURL example:

```ruby
$ curl -i -H "Content-Type: application/x-www-form-urlencoded" -d "email=EMAIL&password=PASSWORD" -X POST https://churchappapi.herokuapp.com/api/v1/users/login
```
## Signup CURL example:
```ruby
$ curl -i -H "Content-Type: application/x-www-form-urlencoded" -d "user[email]=EMAIL&user[password]=PASSWORD" -X POST https://churchappapi.herokuapp.com/api/v1/users
````