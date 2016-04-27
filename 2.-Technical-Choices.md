# Why we chose Ionic

Considering the pros and cons, Team 11 decided to build DiapixUK App as a hybrid web application in native shells. Initially planned as an Android native one, platform flexibility benefits the users of iPhones, iPads, Windows phones, browsers, Android phone and tablets and enables the technique to be more widely used. 

After researching and testing development using Android Studio, we decided to build the app using Cordova and the Ionic Framework, which provide us the following benefits:
- Platform Flexibility
- No installation required (unless it is downloaded as a mobile app)
- Updates are made to the web server without user intervention 
- All users have the same version
- Has a common code base across all platforms
- Easy to update
- Quicker to build, compared to native apps

# Why we chose Heroku

Considering ease of installation, learning curve, core library and available add-ons our choice of platform was Heroku. Integrating databases, synchronization and dynamic dyno allocation makes it a perfect platform, enabling us to focus on improving our algorithms and design. We had considered obtaining a server from the Computer Science department, however, that would increase the overhead in development on the server-side, and may not be supported after the duration of the project. 

Heroku provides a cloud-based platform solution for a lot of server-side, DevOps tasks, which allowed us to spend more time on building the core functionalities; the back-end and front-end of the application.

# Why we chose Postgres

Heroku Postgres is a free build-in SQL database which is easily integrated into Heroku platform, which made it the choice of our platform. Postgres is known for legendary reliability, stability, responsive in high volume environments and cost efficiency for future updated. The current version is could handle up to 10,000 database rows of information for free.

We had previously explored using Apache CouchDB, as it plays well with JavaScript by using the pouchdb node package, however, it did not fit in with the rest of our development stack as it is not as widely supported, and definitely is not supported by Heroku.

# Real-time Database Synchronization 
Express, Socket.io and Sequelize (an ORM, built in Node.js, which supports PostgreSQL and features transaction support, relations, read replications and more). 
Within DiapixUK, Sequelize is used to connect the application to our database, and synchronise data in real-time using Express and web sockets (socket.io).
