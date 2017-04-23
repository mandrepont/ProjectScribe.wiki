# Scribe Server Vision
   While I was able to implement a large amount of features for the project before their are many more I could have implemented. 
### Implemented
 - Flat File database
   - Without data storage what would be the point of a remote note service if it dies one time...
   - Creates database.bak if one does not exist and fills the database model with new or existing data.
 - Note Multiplication 
   - Notes are able to be created, edited, and removed.
 - User Integration
   - Content holders are able to make private notes as well as public notes and edit their note or notes they have permission to edit such as an admin.
 - Authentication
   - While it is largely on the todo list the base auth server and integration is implementation is there allowing for a expandable code without a large rewrite.
### TODO
 - Continued Authentication Support.
   - Currently notes can still be removed and updated by any user who accesses the API.
   - Easy fix, but I have reached my deadline.
 - Proper Database
   - Having a backend SQL database would reduce be the best option for storing all user data and notes.
   - However, using this approach adds another step to getting the server up and running which is why I went for a flat-file database. 
 - Expand API
   - The Note Controller API currently returns all notes on a get that are visible to the user via permissions. 
    - Possible solution is to create list to only return the last x amount of notes. And then implement a server side search function that allows for both content and title search. 
 - Security
    - Currently the API does not take advantage of HTTPS via self-signing cert
    - Dual encryption
      - During the transmission of a note that is private it should be encrypted using a key located in the database for that user.
    - Also if the user, during the creation of the note, would like to encrypt their data let the client use a key or passphrase the server does not have access to and have the client either store or prompt the user for the key when retrieving the note. This was the server does not know the contents of the note. 
 - User Management
   - User should be allowed to be created and managed user api and also a staff api to assign elevated permissions.
   - User will also have access to retrieving the profile while also being able to edit profile info.
   - User api endpoint that acts of a type of profile data layer
     - Note Stats
     - Public Notes
 - API versioning
   - The api should run on versions allowing to let clients upgrade at their own speed.
     - If a client is on a old version it will get a deprecated note in the header.
   - Versioning allows for big API changes to be non-breaking to clients which is a huge plus for business environments and code maintenance. 

# Authentication Server 
### Implemented
 - Identity Server 4
   - Identity server is the backbone of the whole authenication server allowing for the assigning and validation of jwt tokens included from clients.
   - Hardcoded Users with plain-text passwords.
### TODO
 - Database Integration
   - Users should be stored in the general database along with other information about that account, such as; Author id, Scopes, Claims, and SHA512 encrypted passwords coated with a salt and encypted again using SHA 256
     - The reason for using a downward encryption model will make the content very appear to be SHA 256 and force an attacker to bruteforce it using a full hash attack(very long) or rainbow table attack(slightly faster) Mostly a physiological trick to discourage attackers, or atleast I think it is, I am basing this off of my own motivation.
 - OAuth Implementation
   - Allow for external authorization via google or facebook oauth protocol.
   - Better use of scope discovery and claims in the token.

# Scribe Client
 While scribe client is very lacking in what it should be it designed as a command driven terminal application. The client was not the main focus of the project. However, it does provide a proof of concept and helps showcase the backend. Idealilly I would have went for a nice Reactive bootstrap web application. 


### Implemented
 - Basic Command Handler
   - Uses the ICommand Interface to reference all information in the list of current commands.
   - Ability to execute top level commands such as help and `[actionname] -h`
 - Commands
   - Environment Commands.
     - `exit` (exits program)
     - `clear` (clears the console)
   - Other Commands
     - Other commands are found using help and can show more information using the `[actionname] -h` command where the action name is the command you wish to use.
 - Service Integration
   - Using a async and await design the client is able to communicate and authenticate with the auth server and the api sever.
 - Client Side Search
   - Due to the low user base and note volume it made more sense to return every possible note so that the client is able to search with the best algorithm it sees fit.
   - However, as stated above this will not be a good idea with large amounts of data on the server. At the point a the next version of the API will deprecate that method.  
### TODO
 - Allowing for opening arguments such as commands.
 - New UI
   - Move from a console application to a cross-platform application using qt-bindings or other mono solutions if I stick with distributed application.
 - Web Interface
   - A bootstrap based application allowing for API digest would be the best for cross-platform and dependencies.
 - More Commands
   - In a command driven application there can never be enough commands.
 
# Scribe Unit Test
 Unit testing was not the best application for the project, but very needed to showcase the ability to write test and have that implemented in the build script.
### Implemented
 - Controller Test
   - Able to test the controller functions and how it handles adding data to the database.
     - By doing the unit test this way many of the test will also test the service behind the controller. 
### TODO 
 - More Unit Test
   - Much of the code is still untested via unit test.
   - However much of the code cannot be tested via unit test, which leads to my next point.
 - Integrations testing.
   - Integrations test should test the ability for the API to handle mock data
   - Large amounts of test via mock data. 

# Continuous Integration
  I will not follow my standard todo and implemented format as above, however I will talk able how I have things and how I would like them to be. Currently Travis CI retries my current repo every commit and then runs the script I have in .travis.yml I would like to create a better script that will also pack the application and allow a better pipeline so that I can tag commits as release versions via travis. The script must test, build, pack, and publish all projects for best integrations. All of which are very easy to do from the script, however I am lacking the location to publish to. 
  
 