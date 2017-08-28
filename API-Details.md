Welcome to the church App APIs wiki!

## Login CURL example:

```ruby
> $ curl -i -H "Content-Type: application/x-www-form-urlencoded" -X POST -d "email":"EMAIL","password":"PASSWORD" https://churchappapi.herokuapp.com/api/v1/users/login
```
## Signup CURL example:
```ruby
> $ curl -i -X POST -H "Content-Type: application/x-www-form-urlencoded" -d "user[email]=EMAIL&user[password]=PASSWORD" https://churchappapi.herokuapp.com/api/v1/users
````