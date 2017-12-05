Welcome to the church App APIs wiki!

## Signup:
```ruby
$ curl -i -H "Content-Type: application/x-www-form-urlencoded" -H "Church-App-Id: Church_App_ID" -d "user[email]=email&user[password]=password&user[first_name]=first_name&user[last_name]=last_name" -X POST http://localhost:3000/api/v1/users
```

### Response:
{"success":true,"message":"Thanks for signup, Church Admin will review and approve your account.","email":"email","admin_email":"admin_email","status":201}

## Login:
```ruby
$ curl -i -H "Content-Type: application/x-www-form-urlencoded" -H "Church-App-Id: Church_App_ID" -d "email=email&password=password" -X POST https://churchappapi.herokuapp.com/api/v1/users/login
```
### Response:
{"success":true,"user":{"auth_token":"token","email":"email","first_name":"first_name","last_name":"last_name","user_status":true/false,"user_contact":null},"admin_email":"admin_email","church_name":"church_name","church_address":"church_address","status":201}

## Events list for church [GET]
```ruby
$ curl -i -H "Content-Type: application/x-www-form-urlencoded" -H "Church-App-Id: Church_App_ID" -H "AUTH-TOKEN: TOKEN" -X GET https://churchappapi.herokuapp.com/api/v1/events
```
### Response:
{"success":true,"events":[{"name":"Morning Pray","event_venue_name":"Dwarka community church, Amberhai","start_date":"2017-12-05","end_date":"2017-12-05","speaker_name":"Anil John","event_banner":"https://churchappapi.herokuapp.com/uploads/event/event_avtars/1/hope-and-happiness-1024x418.jpg"}]}

## Update user contact info [POST]
```ruby
curl -i -H "Content-Type: application/x-www-form-urlencoded" -H "Church-App-Id: Church_App_ID" -H "AUTH-TOKEN: TOKEN" -d "first_name=first_name&last_name=last_name&contact_number=1212121212&contact_show=true/false" -X GET https://churchappapi.herokuapp.com/api/v1/users/contact_update
```
### Response
{"success":true,"first_name":"first_name","last_name":"last_name","contact_number":"contact_number","contact_show_to_all":true/false,"message":"Contact details updated successfully!"}

## Get all contacts of users for same church [GET]
```ruby
curl -i -H "Content-Type: application/x-www-form-urlencoded" -H "Church-App-Id: ChurchApp_41241" -H "AUTH-TOKEN: 22c1ac2273a146e794e342c1b2802ac9" -X GET https://churchappapi.herokuapp.com/api/v1/users/get_user_contact
```
### Response:
{"success":true,"contacts":[{"name":"name","contact_number":"contact_number"}]}