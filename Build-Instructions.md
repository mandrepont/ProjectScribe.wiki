# Building and Running Project Scribe
 - First you must install the .net core sdk. Instructions for doing that can be found [HERE](https://www.microsoft.com/net/core#windowscmd)
 - Navigate to a desired location for the project
 - Execute `git clone git@github.com:Smallxmac/ProjectScribe.git` or download the repository.
 - Next you must restore the dependencies in each project you wish to run.
 - REPEAT following steps in all main project folders other than the test folder.
   - ``dotnet restore``
   - ``dotnet run``

All projects should load and expose the API to the localhost using port 5001 for the API and 59060 for Auth.
Check out and test the API using the client, or http://localhost:5001/swagger   