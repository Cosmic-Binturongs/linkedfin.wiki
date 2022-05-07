# Admin access 

| Request | Endpoint | Description |
--- | --- | ---
GET | admin/ | Access the Django Admin panel

# Users profile

| Request | Endpoint | Description |
--- | --- | ---
GET | profile/user/ | Get the current user profile information
PUT | profile/update/ | Update the user profile information

# Users registration/login

| Request | Endpoint | Description |
--- | --- | ---
GET | accounts/csrf_cookie/ | Get CSRF token to authenticate the user session
GET | accounts/authenticated/ | Check if the user is authenticated
POST | accounts/register/ | Register new user
POST | accounts/login/ | Log in existent user
DELETE | accounts/delete/ | Delete existent user
POST | accounts/logout/ | Log out existent user
GET | accounts/get_user/ | Get the current user

# Projects
| Request | Endpoint | Description |
--- | --- | ---
GET | projects/id | Get existent project project
POST | projects/ | Create new project
PUT | projects/id | Update existent project
DELETE | projects/id | Delete existent project 




