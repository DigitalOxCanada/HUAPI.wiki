# Tools
* Visual Studio 2018 Community Edition
* .Net Core SDK 2.1

# Core Application
Built in [C# Asp.Net Core 2.1](https://docs.microsoft.com/en-us/aspnet/) using Razor pages and as a self-hosted solution.  All project dependencies are Nuget packages and [libman](https://github.com/aspnet/LibraryManager) includes.  Bower and Npm were removed in favor of libman.

# Logging
[Serilog](https://serilog.net/) is a great logging library.  Even greater when combined with the [Seq](https://getseq.net/) server to receive the logs.  Seq is a great product to centralize logging coming from many sources into a single dashboard.

# Scheduled Tasks
[Hangfire](https://www.hangfire.io/) is a background processing library to handle our scheduled/recurring tasks.  Comes with a built in dashboard.

# Database O/RM
[Entity Framework Core](https://github.com/aspnet/EntityFrameworkCore)

# API Documentation
[Swagger](https://swagger.io/) Automated documentation build from the controller code comes with a dashboard.

# Client Side
* JQuery 3.x - browser asynchronous functionality
* Bootstrap 4.x - to create responsive design
* Font-Awesome 5.x - latest icon set
* Syncfusion Community Edition - free set of common javascript controls
* Razor - html/C# pages


