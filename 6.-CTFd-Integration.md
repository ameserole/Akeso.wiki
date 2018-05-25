# Integrating with CTFd
Integrating `Gitlab` with CTFd is relatively easy and can make the users experience more seamless. Gitlab comes with an API interface for adding and editing users: https://docs.gitlab.com/ce/api/users.html. Including a python module http://python-gitlab.readthedocs.io/en/stable/gl_objects/users.html.  

## User Creation
To integrate the user creation I added this script into the registration code in CTFd's [auth.py](https://github.com/CTFd/CTFd/blob/master/CTFd/auth.py#L138) 
```
gl = Gitlab('<Server Address>', private_token='<token>')
name = re.sub(r'\W+', '_', name)
user_data = {'email': email, 'username': name, 'name': name, 'password': password, 'confirm': 'false'}
try:
    user = gl.users.create(user_data)
except:
    print "Unexpected error:", sys.exc_info()[0] 
```
The regex `name = re.sub(r'\W+', '_', name)` replaces all special characters with underscores. This is because Gitlab does not allow usernames with special characters and will cause the registration to fail. 

## User Password Reset
The following code can also be added to the password reset code is CTFd's [auth.py](https://github.com/CTFd/CTFd/blob/master/CTFd/auth.py#L83)
```
gl = Gitlab('<Server Address>', private_token='<token>')
try:
    user = gl.users.list(username=team.name)[0]
    user.password = request.form['password'].strip()
    user.save()
except:
    print "Unexpected error:", sys.exc_info()[0] 
```
This code will update the users temporary password to their new password.  
An Admin access token can be created under `Settings` -> `Access Tokens` for the Adminstrator account.  
This code could probably be easily made into a CTFd plugin.