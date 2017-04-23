This page explains what each solution was intended to do and how they work together. All projects are created with DOT NET CORE which creates it own problems which are documented in the code, but cross-platform was more important. 

# Scribe Server
   Scribe server is the ASP.NET Core API and depends on the authentication server function properly. The API is in charge of managing notes while also the front line for communicating with all types of clients that may connect. While the server is written in C# I created it this way so that any service and access the data the API server sends out or takes in. This was a front end developer was as free as could be.

# Authentication Server
   Most of the authentication server simply validates JWT Tokens(https://jwt.io/) while also issuing them based on hard coded TestUsers. The Authentication server follows OpenId and OAuth policies in handling the tokens and validation. However, in my current solution most of the functions are wasted and not implemented simply due to the large amount of overhead it will add for this application that is not currently needed. Though the reason I did not use basic http auth in Scribe Server is to lay the foundation for future usage. This project relies heavily on IdentityServer4.

# Scribe Client
   Scribe client was created as a simple, but functional command driven environment. Commands follow a strict interface which allows for easy addition and formation of new commands. Most of the commands rely on interacting with a service controller that will user async and await task to call the API while note blocking the program. However, that async await design pattern is slightly implemented I do not take advantage of it due to no need to in a simple example.

# Scribe Test 
   While this group of projects does not do well with unit test, I still implemented a few for the sake of Contentious Integration. What this type of solution group needs is really integration test which requires a large amount of Mock data that I was not able to produce.
