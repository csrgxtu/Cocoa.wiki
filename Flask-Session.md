how flask implement session?

### What's the basic principle of session?
As we know, HTTP is stateless, so in web development, if a user wants to get his or her private information, there is no guarantee that the user will get it right or the private information stays private. for example, if user B knows the id of user A's order id, then user B will use this id query the server and will get the data that shouldn't been seen by user B.

To solve this problem, web developers came up with session. when a user first login correct, the web applications will generate a id, and store the id as key with the user private information(user login info, i.e. user info) as the value stored temporarily on the server(temp file, memory, database, Redis etc). and will return this id to client. then client need to carry this id in the following request, and web applications will first retrieve the id and check if the corresponding user info in the temp storage, if yes, then it is a secure request, otherwise, need the client login. normally the id is returned to client through HTTP header Set-Cookie and the id carried to server is through request.Cookies.

### How it implement generally?
When enabled the session in your web application, after successful login, server will generate a unique string as the session key, and when return, will indicate the client set the Cookies by "Set-Cookie" HTTP command. and then client will store the id into the local storage. when client do the following request, it will carry the id in the HTTP header. when web application receives the request, first retrieve the id from request, and then check if the client has logged in and if the client have the rights to access the private resource.

### How Flask do it?  
```python
from flask import Flask, session
import json


app = Flask(__name__)


@app.route('/user_info')
def user_info():
  user_info = session.top('user_info')
  return json.dumps(user_info, indent=2)


@app.route('/login/<username>')
def login(username):
  session['user_info'] = {
    'username': username,
    'avatar': 'http://t.com/7yf32f.jpg'
  }
  return '{} logged in'.format(username)


@app.route('/logout')
def logout():
  session.pop('user_info')
  return '{} logged out'.format(username)


# secret_key
app.secret_key = 'A0Zr98j/3yX R~XHH!jmN]LWX/,?RT'


if __name__ == '__main__':
  app.run()
```

```bash
# try to get user info without session
http GET http://localhost:5000/user_info
HTTP/1.0 200 OK
Content-Length: 14
Content-Type: text/html; charset=utf-8
Date: Tue, 08 Aug 2017 04:14:42 GMT
Server: Werkzeug/0.12.2 Python/2.7.6

not in session

# login with a username
http --session=/tmp/flask_session.json GET http://localhost:5000/login/archer
HTTP/1.0 200 OK
Content-Length: 16
Content-Type: text/html; charset=utf-8
Date: Tue, 08 Aug 2017 04:16:12 GMT
Server: Werkzeug/0.12.2 Python/2.7.6
Set-Cookie: session="9PhQ4YMRDwAcYjNyuZEyTeCslww=?user_info=KGRwMApTJ3VzZXJuYW1lJwpwMQpWYXJjaGVyCnAyCnNTJ2F2YXRhcicKcDMKUydodHRwOi8vdC5jb20vN3lmMzJmLmpwZycKcDQKcy4="; Path=/

archer logged in

# the session in JSON format
{
    "__meta__": {
        "about": "HTTPie session file",
        "help": "https://httpie.org/docs#sessions",
        "httpie": "0.9.9"
    },
    "auth": {
        "password": null,
        "type": null,
        "username": null
    },
    "cookies": {
        "session": {
            "expires": null,
            "path": "/",
            "secure": false,
            "value": "\"9PhQ4YMRDwAcYjNyuZEyTeCslww=?user_info=KGRwMApTJ3VzZXJuYW1lJwpwMQpWYXJjaGVyCnAyCnNTJ2F2YXRhcicKcDMKUydodHRwOi8vdC5jb20vN3lmMzJmLmpwZycKcDQKcy4=\""
        }
    },
    "headers": {}
}

# access the private user info with session
http --session=/tmp/flask_session.json GET http://localhost:5000/user_info
HTTP/1.0 200 OK
Content-Length: 66
Content-Type: text/html; charset=utf-8
Date: Tue, 08 Aug 2017 05:15:38 GMT
Server: Werkzeug/0.12.2 Python/2.7.6

{
    "avatar": "http://t.com/7yf32f.jpg",
    "username": "archer"
}

# logout and destroy the session
http --session=/tmp/flask_session.json GET http://localhost:5000/logout
HTTP/1.0 200 OK
Content-Length: 17
Content-Type: text/html; charset=utf-8
Date: Tue, 08 Aug 2017 05:19:48 GMT
Server: Werkzeug/0.12.2 Python/2.7.6
Set-Cookie: session="8lHyFtG/czKNFHuvsD4O7Z1ydoI=?"; Path=/

archer logged out

# the session data after logout
{
    "__meta__": {
        "about": "HTTPie session file",
        "help": "https://httpie.org/docs#sessions",
        "httpie": "0.9.9"
    },
    "auth": {
        "password": null,
        "type": null,
        "username": null
    },
    "cookies": {
        "session": {
            "expires": null,
            "path": "/",
            "secure": false,
            "value": "\"8lHyFtG/czKNFHuvsD4O7Z1ydoI=?\""
        }
    },
    "headers": {}
}
```
