> Welcome to the KTH-IV1201-Recruitment-Application wiki!

# Architectural decisions (Project group 1):
  ## Project group 1 take decisions to use `Version 1` and our decisions to use in this Application: 

* ### We using:
   * Server-Side Rendering
   * [`PostgreSQL`](https://www.postgresql.org) for a web application.
   * Framework [`Express.js`](https://expressjs.com) is a back end web application framework for building RESTful APIs with [`Node.js`](https://nodejs.org/en/).
   * [`Firebase`](https://firebase.google.com/docs/hosting) to hosting
   * Language [`javascript`](https://www.javascript.com)
   * Brows `Chrome 110`, `Safari 16.3`, `Edge 110` and `firefox 110` 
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
       * Logs - folder for various logs
       * index.js - main application file
       * db.js - database connection file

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
     * nodemon- used for running app localy


* ### Build tool:
   * [`GitHub`](https://github.com/Hawkrin/KTH-IV1201-Recruitment-Application) 
