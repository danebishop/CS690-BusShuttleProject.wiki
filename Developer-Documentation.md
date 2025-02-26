This document is hot to replicate the development environemnt for this project. 

## SDKs and Tools
* Install .NET SDK Version 8 from official page or through packages in your linux distro
* Install Git from the official page or through packages in your linux distro

## Close the repository in your local
* Run the following command in your local 
* * `git clone [https://github.com/danebishop/CS690-BusShuttleProject]`(https://github.com/danebishop/CS690-BusShuttleProject)

## Testing 
* CD into the solution folder
* * `cd BuShuttleProject`
* Run the test command
* * `dotnet test` (if you can see tests passing, your successfully have the dvelopment environment)

## Running program
* Go inside project directory 
* * `cd BusShuttleProject`
* * `cd BusShuttle`
* * `dotnet run `

## Development
* Create a branch 
* Perform Changes
* Test Locally and make sure passing
* Commit / push your branch 
* Create a pull request 

## Make a release
* Inside soluntion directory
* * `dotnet publish`
* * Copy/Past 'stops.txt' file to publish folder 
* * `zip -r BusShuttle.zip * ` to create zip 
* Create a release in github with appropriate version number and notes 