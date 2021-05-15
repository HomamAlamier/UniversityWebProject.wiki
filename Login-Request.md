## Login:
send a POST request to the link [WebsiteURL]/mobile/api/json/login containing the following content as JSON :
{
    "email": "[email]",
    "password": "[password]",
    "devicename": "[devicename]"
}

if the request success you will receive user data with a token to use. as an example if we send this JSON 👍 
{
"email": "owner@laravel.com", 
"password": "adminowner123", 
"devicename": "testDevice"
}
we will receive:
{
"Username":"Owner",
"CreatedAt":"2021-05-15 10:23:51",
"Email":"owner@laravel.com",
"Lastlogin":"2021-05-15 10:23:51",
"token":"S4sKkssJOUSf5uVBzfXpmBeKCpIEjotW"
}
