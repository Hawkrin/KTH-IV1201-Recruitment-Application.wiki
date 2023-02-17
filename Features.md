# Authentication

Authentication is done with the help of Sequelize, Validator and Validator-express.

# Authorization

Authorization is done with the help of JWT. It's implemented as a middleware function which are passed to all the routes where a user needs to be authorized.

# Logging

The applicationt got a middleware function that handles logging with help of the framework Winston. In total there
are 5 logs being written:

* error.log -> logging the errors messages happening in the application
* info.log -> logging all requests and queries being handled.
* warn.log -> logs if a user tries to login to many times from the same IP, this is due to hacking prevention.
* fake_mail.log -> imitates a mail which is used for reseting a forgotten password
* combined.log -> combines all of the above mentioned logs

# Javadoc

Javadoc comments are written for all functions. They are to describe briefly what the functionality is as well as stating what type of parameters are taken in as input.

# Password Encryption

The passwords are being encrypted with the help of the dependency bcrypt. All new users passwords are encrypted upon registration and all the old users password in the database have also been encrypted for safety.

# Transactions

Each transaction being made are illustrated via the help of sequalize transaction tools. It can also be seen in the console and logs.

# Internationalization and localization of web pages

There's a folder called lang which contains a template for implementing new languages. Currently to viable languages are available(English and Swedish). The language files are saved as JSON.

# Internationalization and localization of database

There's a table added to the database called translation which holds the English and Swedish version of the Competence names. And when the language change happen on the web pages it also happens in the database, so the fetched data is in the appropriate language.

# Server-side validation of data entered in HTML forms.

This is done with the help of express-validator and can be seen in all route files together with the EJS files.

# Views consist of different parts

A header is visible from all routes and it's implemented as a EJS partial.

# Data Migration

Not implemented yet.

# Validation in the integration layer

This is done with the help of validator. We both validate the type of data that we transfer but also if the data required for certain operations exist in the database.









