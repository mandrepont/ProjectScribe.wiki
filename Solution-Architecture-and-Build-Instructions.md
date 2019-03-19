# Architecture Overview
## Scribe Server
   Scribe server is an ASP.NET Core API and depends on the authentication server function properly. The API is in charge of managing notes while also acting as a handler for any client that connects to the rest API this application exposes. While the server is written in C# the clients do not have the same constraint. Any client that can consume a REST API will be able to communicate with the Scribe Server.

## Authentication Server
   The authentication server simply validates JWT Tokens(https://jwt.io/) while also issuing them based on hard-coded test users. The Authentication server follows OpenId and OAuth policies in handling the tokens issuing and validation. However, in my current solution most of the functions are wasted and not implemented simply due to the large amount of overhead it will add for this application that is not currently needed. Scribe Authentication Server relies heavily on IdentityServer4.

## Scribe Client
   Scribe client was created as a simple, but functional, command-driven environment. Commands follow a strict interface which allows for easy addition and formation of new commands. Most of the commands rely on interacting with a service controller that will use an async task to call the API while not blocking the program. However, that async/await design pattern is not fully implemented.

# Building and Running Project Scribe
## Install GIT
 - [Click Here](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) for a detailed guide for installing git on the various operating system.

## Installing .NET Core SDK (Software Development Kit)
 - Navigate to the [.NET Core 1.1 SDK download page](https://dotnet.microsoft.com/download/dotnet-core/1.1)
 - Download the installer that is used for your current operating system.
 - Run the installer and continue with instructed steps 

## Cloning the project
 - Navigate to a desired location for the project
 - Execute `git clone git@github.com:Smallxmac/ProjectScribe.git` or download the repository from the main GitHub page.
   - By default, git will clone the master branch. If you wish to build a different branch then you must checkout that branch.
   - For more instructions on how to checkout a branch in git [click here](https://git-scm.com/docs/git-checkout)

## Restoring Dependencies For All Projects
 - In the same folder, you cloned the project into, open a Command Prompt or Unix Terminal.
 - Run `dotnet restore` from the terminal.
   - The output should be similar to the following;
```
 C:\Projects\ProjectScribe>dotnet restore
  Restore completed in 55.94 ms for C:\Projects\ProjectScribe\ScribeServer\ScribeServer.csproj.
  Restore completed in 38.14 ms for C:\Projects\ProjectScribe\AuthenicationServer\AuthenicationServer.csproj.
  Restore completed in 55.94 ms for C:\Projects\ProjectScribe\ScribeTest\ScribeTest.csproj.
  Restore completed in 55.94 ms for C:\Projects\ProjectScribe\ScribeClient\ScribeClient.csproj.
  Restore completed in 16.87 ms for C:\Projects\ProjectScribe\ScribeServer\ScribeServer.csproj.
```

## Building Each Project
 - From the root folder repeat the following steps in each of the listed folders.
   - ScribeServer/
   - ScribeAutenicationServer/
   - ScribeClient/
 - Navigate the terminal to the approperate folder.
 - Run `dotnet build` from the terminal.
   - You should expect the following output;
```
C:\Projects\ProjectScribe\ScribeClient>dotnet build
Microsoft (R) Build Engine version 15.9.20+g88f5fadfbe for .NET Core
Copyright (C) Microsoft Corporation. All rights reserved.

  Restore completed in 34.7 ms for C:\Projects\ProjectScribe\ScribeClient\ScribeClient.csproj.
  ScribeClient -> C:\Projects\ProjectScribe\ScribeClient\bin\Debug\netcoreapp1.1\ScribeClient.dll

Build succeeded.
    0 Warning(s)
    0 Error(s)

Time Elapsed 00:00:03.02
```

## Starting API Server
 - From the root folder, navigate the terminal to `ScribeAuthenicationServer\`
 - Run `dotnet run` from the terminal.
  - The terminal should say, "Application is listening at http://localhost:59060" if successful.
 - From the root folder, open a new terminal in `ScribeServer\`.
 - Run `dotnet run` from the terminal.
  - The terminal should say, "Application is listening at http://localhost:5001" if successful.
 - The API Server is now fully online.

## Starting The Client
 - Open a new terminal in the root project folder.
 - From the root folder, navigate the terminal to `ScribeClient`.
 - Run `dotnet run`
  - If successful, you will now be in a terminal based note taking application
  - You can use the help command to figure out more information on how to use the client application.  