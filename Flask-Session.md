how flask implement session?

### What's the basic principle of session?
As we know, HTTP is stateless, so in web development, if a user wants to get his or her private information, there is no guarantee that the user will get it right or the private information stays private. for example, if user B knows the id of user A's order id, then user B will use this id query the server and will get the data that shouldn't been seen by user B.

To solve this problem, web developers came up with session. when a user first login correct, the web applications will generate a id, and store the id as key with the user private information(user login info, i.e. user info) as the value stored temporarily on the server(temp file, memory, database, Redis etc). and will return this id to client. then client need to carry this id in the following request, and web applications will first retrieve the id and check if the corresponding user info in the temp storage, if yes, then it is a secure request, otherwise, need the client login. normally the id is returned to client through HTTP header Set-Cookie and the id carried to server is through request.Cookies.

### How it implement generally?
When enabled the session in your web application, after successful login, server will generate a unique string as the session key, and when return, will indicate the client set the Cookies by "Set-Cookie" HTTP command. and then client will store the id into the local storage. when client do the following request, it will carry the id in the HTTP header. when web application receives the request, first retrieve the id from request, and then check if the client has logged in and if the client have the rights to access the private resource.

### How Flask do it?  
