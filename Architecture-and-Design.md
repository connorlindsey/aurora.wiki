## Application Purpose
A minimalist app to track goal completion over months and years. Users create aims (exercise, read, etc.) and track whether they completed them or not each day. The app is purposefully simple so that we can practice building a robust infrastructure around it (both technically and business-wise).

## Summary of Architecture
Our application can be divided into two main components. First, the client will be a javascript based web application. We’ll use HTML, CSS, Javascript and a number of additional libraries (React.js, Next.js) to build the client.  Second, the server will be a Node.js web server. These two components will interact with each other via a REST Web API. 

### Server
The server will exist as a collection of services, models and controllers that work together to perform most of the necessary computation for the application. The server will be written in Node.js, using the express framework, and will be hosted on Heroku. We will use a Postgresql database with the server. These components are as follows: 
- Functionality to manage the Creation, Reading, Updating, and Deletion of data. 
- A service to handle authentication and authorization.
- A service to handle billing and subscriptions. 
- A service to handle user notifications. 


### Client
The client will exist as a GUI that the user can interact with. The client will be a web application built with Next.js, a server rendered React framework, and will be hosted on Vercel. It will have functionality allowing the user to perform the following functions:
- Signup/Login to the application
- Create, Read,Update, Delete all data relating to the tracking of aims.
- Manage subscription / billing. 
- Manage account settings. 
- Manage notification settings. 

## Data Design Strategy
Our data design strategy can be simplified in three words; domain driven design. Our overarching strategy for this application is to create a robust and useful app that provides value with little need for continued input. Data design driven by the domain we are modelling will keep us in line with our goal of robustness. With this being said, we currently have plans to model the following domains:
- Users
- Aims

## Roles
Currently our team consists of two developers: Trevor Lane and Connor Lindsey. As a smaller team, we each must fluidly move through different parts of the system, devoting the most time to the most urgent needs. We feel confident in our ability to do so.

## Problems 
Our main constraints are small team size and time. This means we must be disciplined and make smart decisions when deciding what to work on. We know we won’t be able to build many of the features that would be nice to have. Although these constraints limit us in some ways, they also motivate us to focus and work on the most important tasks. So they may be good constraints rather than problems. 
 
