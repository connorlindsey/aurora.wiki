## Objectives
We will deliver a fully functional application according to our project requirements. To help accomplish this, we will establish team best practices to prevent, discover, and resolve bugs quickly through tools and processes.

## Tools
Our frontend and backend will be written in Typescript, providing us static analysis of our system, catching a wide variety of common bugs in Javascript applications. In addition to a type system, we will implement unit tests in key parts of our system using Jest. As a stretch goal, we will test our main user flows with Cypress as a form of end to end test. Cypress will load a headless browser (Selenium) and navigate our application to detect any major flaws.

We will also implement CI/CD tools to build and deploy our application, further exposing bugs at build time. The server will run on Heroku and our frontend on Vercel. As a stretch goal, we will implement Sentry or another monitoring service in our application to monitor bugs and exceptions. As another stretch goal, we will integrate our testing suite into our CI/CD, requiring all tests to pass before any PR can be merged.

## Processes
We will conduct weekly code reviews at a minimum. By working on branches (trunk-based development), we can maintain a clean Git history which will make it easier to track changes in the app. 

We will additionally conduct usability testing before delivering our final project. These usability tests will require users to go through each of the main features of the application successfully and will help ensure most major bugs are caught and resolved.