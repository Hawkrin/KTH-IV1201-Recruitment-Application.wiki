# Authorization

Authorization is done with the help of JWT. It's implemented as a middleware function which are passed to all the routes where a user needs to be authorized.

# Logging

The applicationt got a middleware function that handles logging with help of the framework Winston. In total there
are 5 logs being written:

error.log -> logging the errors messages happening in the application
info.log -> logging all requests and queries being handled.
warn.log -> logs if a user tries to login to many times from the same IP, this is due to hacking prevention.
fake_mail.log -> imitates a mail which is used for reseting a forgotten password
combined.log -> combines all of the above mentioned logs