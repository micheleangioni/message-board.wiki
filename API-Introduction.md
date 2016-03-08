Message Board pretends to be an all-inclusive package to empower modern applications of a full featured message board, ready to the use. Today, most modern application run a quite complex front end, often built around Javascript frameworks such as VueJs, Angular or React. 

Therefore, the first step to use Message Board would be to create an API, in order to use it asynchronously from the front end, mostly via ajax calls. This is the reason why Message Board provides you a complete and highly customizable API so that you don’t have to bother yourself about that.

In order to have an as simple as possible user authentication and to be easily integrable into most existent applications, [Json Web Tokens](https://jwt.io/introduction) have been chosen. [Tymon’s jwt-auth package]( https://github.com/tymondesigns/jwt-auth) will handle them.

However, if your application already has its own authentication system, maybe using more complex setups such as an OAuth 2 server, you can customize the behavior of the Message Boards’ API by using your own Laravel Middlewares or directly disabling the authentication endpoints. Most MB endpoints just need a valid token to pass authentication.

All data sent to the API must be in json format, as well as all data received will be json. Xml is not supported.

It is important to note that if the API is not enabled in the config file, no useless overhead will be generated when using Message Board in the backend.