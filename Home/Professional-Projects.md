# Summary of Professional Projects From [[2015 to 2018]]

click this link for descriptions of greater detail:  [[2015 to 2018]]

## Created an internal data hosting management platform opening a new recurring annual revenue stream averaging two million dollars

### Summary

- Enabled internal employees to request, rapidly inspect, compare, and manage reports, as well as configure automated reporting via a Web UI; a later update that depended on a new web service (described below) enabled automated billing from this same Web UI
- Queue-based complex processing enabled granular reporting of billable internally-hosted data on a per-customer basis
- C#, .NET Framework, ASP.NET MVC, SQL Server, IIS, HTML, CSS, JavaScript, jQuery, Ajax

### Details

- As a part of my employer's suite of services, we needed a way to report to and bill customers for their data we hosted internally
- This new reporting system resulted in a new recurring annual revenue stream averaging two million dollars
- ASP.NET MVC 4 Web App hosted on IIS, with Razor Views, written in C#, HTML, CSS, JS, and frequent use of Ajax
- BLL: Written in C#, this layer is keeping the logic that handles complex business rules separated from persistence and presentation layers
- DAL: Written in C# using ADO.NET and utilizing the repository pattern to logically separate calls to various SQL Server instances and databases. Some of these DAL methods call to stored procedures, and some utilize inline T-SQL parameterized queries
- One SQL Server database serves as persistence for the web app
- Multiple C# server-side processing console applications for file scanning, email notifications, and nightly data syncing

## Created a scalable on-premises web service that submits billing charges from internal applications to the company cloud-based ERP system

### Summary

- The service exposes a REST API; logs metadata for and transforms all requests; and submits charges by consuming the ERP’s API
- Created an HTTP client library for client applications to reference and utilize when sending requests to the web service
- C#, .NET Framework, ASP.NET MVC Core, web API supporting XML and JSON, Azure Service Fabric, NetSuite’s SuiteTalk WSDL

### Details

- Every month, employees had to manually enter the report data (produced by the above reporting system) in NetSuite for billing
- Created a new internal web service enabling the users to send report data to NetSuite directly from the reporting system
- This web service is written in C#, runs as a self-hosted application on an on-premises Azure Service Fabric cluster and utilizes various SF libraries and ASP.NET Core libraries
- This web service exposes a REST API to internal applications, validates the requests, and transforms them into web requests compliant with NetSuite's WSDL
- The web service captures EventSource events and sends structured log data via Microsoft Diagnostics EventFlow to an Elasticsearch cluster
- Created an API client library for any application to reference that needed to submit HTTP requests to this web service
- Created a large body of documentation including a product roadmap, NetSuite research, MSA and ASF research, an API contract

## New Web API Collaboration

- Worked with the team’s architect on the design of a new fairly complex REST style web API over a server-side piece that was planned for serving various thin web UI clients

## Research of Modern Web UI Frameworks and Libraries

- Our team was considering integrating modern web UI technologies into our existing stack in a targeted, value-based fashion
- We hoped to gain benefits such as rapid UI development, prototyping, clean code, improved code reuse, and a higher degree of interactivity in our application UIs where practical
- Researched general design techniques and principles such as
    - server-side vs client-side rendering, mobile first design, two-way vs one-way data binding, client-side routing, client-side state management, isomorphic rendering, transpilation, JavaScript Module systems such as CommonJS, AMD, and ES6 Modules
- Researched specific libraries and frameworks and development tools including Bootstrap, Node.js, React, Angular, NPM, Webpack, Babel
- Prototyped an example web app with targeted integration of select web UI technologies
    - An ASP.NET MVC Web App targeting .NET Framework 4.7.2 with Razor views using the following technologies that were new for our team
    - Bootstrap style sheets and Reactstrap JS module for styling
    - React.js written in ES6 and JSX for designing reusable JavaScript components
    - NPM running Webpack using Babel for transpilation
    - Fetch API for Ajax
