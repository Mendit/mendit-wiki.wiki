This application is a Single page application, developed to target Web-browsers, Mobile and Tablet devices.

#### Basic data flow:
![Basic Data Flow](https://github.com/Mendit/mendit-wiki/blob/master/resources/images/Mendit_Architecture.png)

#### 1. Client side Logic

Technologies used for client-side development
 * Javascript
 * HTML, HTML5
 * CSS, CSS3
 * AngularJS
 * Bootstrap
 * Jquery
 * Some other UI related technolgies

#### 2. Load Balancer

A load balancer distributes load between multiple server instances and avoids overload of a single instance. It provides a single point of connection in front of multiple instances of a server and selects the server instance to direct the connection request.

(Technology stack for this needs to be figured out)

#### 3. MongoDB
Provides persistent database storage for:
 * Users details
 * Developers details
 * Bugs reported
 * Notifications
 * Chat history
 * Gamification details (points and rewards)
 * Invitations
 * Signups details (for mas-mailers, news-letters)

#### 4. Redis Cache
Redis cache provides in-memory information that servers can access to minimize database access.  Since we can access information  from a cache much more quickly than information from a database.

**Redis cache is used for:** 
 * Session information about logged-in users


(Need to figure out some more usage of this as Development Progresses)

#### 5. RabbitMQ Queue
Messaging enables software applications to connect and scale. Applications can connect to each other, as components of a larger application, or to user devices and data. Messaging is asynchronous, decoupling applications by separating sending and receiving data.

RabbitMQ is used to send queued messages between server components.  The advantage of a queue over a WebSocket connection is the server application that writes a message to the queue can then go on about its task without having to wait for that message to be processed.

**The following can be done by using RabbitMQ:**
 * You may be thinking of data delivery, non-blocking operations or push notifications. Or you want to use publish / subscribe, asynchronous processing, or work queues. All these are patterns, and they form part of messaging.
 * Logger Server reads messages from this queue and records each message in the database.  Logger Server can write selected activities to a watcher queue.
 * Watcher Server reads messages from the watcher queue and determines whether notifications are in order.  When a notification is warranted, Watcher Server writes the notification into the notify queue.
 * Notify Server reads messages from the notify queue and determines if and how to send notifications to users.  This may involve writing notifications to the comm queue for push notifications to connected clients.
 * Comm Server reads messages from the comm queue and pushes real-time notifications to connected clients.

#### 6. Resource Server
Resource Server performs the following set of functionalities::
* User and Developer login
* User and Developer sign up
* Bug reporting
* User and Developer accounts details management
* Any other tasks related to the CMS.

A UI client connects to Resource Server via the HTTP protocol.

#### 7. Logger Server
Logger Server performs the following set of functionalities::
 * Writes all the activities to the respective databases
 * Selects activities to send them to the Watcher Server and writes them to the watcher queue.

#### 8. Watcher Server

Watcher Server performs the following set of functionalities::
* Monitors the activities logged into the watcher queue
* When there is a condition to send notification, it sends the information to the Notify Server by writing to the notify queue

#### 9. Notify Server
Notify Server performs the following set of functionalities::
* When a notify message is received in its queue
  1. Get information about which user is related to that notifications
  4. Send notifications to users depending on the settings selected (In-app or Push notification)

#### 10. Comm Server
Comm Server performs the following set of functionalities:
 * Send notifications to the connected users

A UI client connects to Comm Server via the WebSocket protocol.


#### 11. Chat Server
Chat Server performs the following set of functionalities:
 * Provides the feature of chat to the users
 * logs the history of chat into the Database through logger server

(Technology stack needs to be figure our for this)