> Welcome to the KTH-IV1201-Recruitment-Application wiki!

# Architectural decisions (Project group 1):
  ## Project group 1 take decisions to use `Version 1` and our decisions to use in this Application: 

* ### We using:
   * Server-Side Rendering
   * [`PostgreSQL`](https://www.postgresql.org) for a web application.
   * Framework [`Express.js`](https://expressjs.com) is a back end web application framework for building RESTful APIs with [`Node.js`](https://nodejs.org/en/).
   * [`Firebase`](https://firebase.google.com/docs/hosting) to hosting
   * Language [`javascript`](https://www.javascript.com)
* ### Architecture pattern:
   * `MVC` [Model–view–controller](https://en.wikipedia.org/wiki/Model–view–controller) 
   * MVC with extra folders for util, assets and routing.
       * Model - Sequelize models
       * View - html files written via EJS framework
       * Partials - EJS files which are used by other EJS files.
       * Controller - functions which manipulates the data from the models
       * Routing - All get/post requests
       * Util - extra “helper files”
       * Assets - CSS files used by the EJS files.
       * Middleware - external middleware files, such as JWT config
       * Lang - language files for internatialization
       * index.js - main application file
       * db.js - database connection file
       * varius .log files.

* ### Dependencies:
  * A list of various dependencies used in the project:
     * bcrypt - hashing the passwords via salts
     * connect-flash - sending messages such as error-messages to the view files
     * dotenv - for secure connections
     * lodash - special utility functions
     * memory store, express-session, cookie-parser - used for storing variables in sessions.
     * pg, pg-hstore - used for Sequelize connection to postgres.
     * validator - used for validating in the integration layer.
     * validator-express - used for validating in the view layer.
     * ejs - engine for writing html files which works with javaScript.
     * winston - tool for writing logs.
     * sequelize - ORM for connection to a Postgres database


* ### Build tool:
   * [`GitHub`](https://github.com/Hawkrin/KTH-IV1201-Recruitment-Application) 
* ### Mockup:
   * [`Lucidchart`](https://lucid.app/lucidchart/309115e0-d378-4284-8d9e-af3f1bf928fb/edit?viewport_loc=-361%2C-105%2C4054%2C1966%2C0_0&invitationId=inv_5acebffc-aff1-4ffe-96cd-8dfeca725c93) 