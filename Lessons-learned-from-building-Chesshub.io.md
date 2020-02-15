I spent most of my (little) career until now building web applications using the MVC pattern with action-based (Spring MVC, Struts2, Servelt/JSP) and component-based (Tapestry, JSF) Java technologies. It has always been a classical model where the client sends a request to a server which responds with a HTML page. I have also built ajax powered web apps but I never got the chance to develop a real time single page application with a modern Javascript framework like Angular, Backbone or Ember.

So I decided to give it a try by building ChessHub.io with a completely new technology stack and way of thinking:

* Moving form Java to Javascript
* Moving from SQL to NoSQL
* Moving from multi-threaded Java servers to the single threaded NodeJS
* Moving from classic MVC + Ajax to real time with ExpressJS and Socket IO
* Moving from synchronous processing to an asynchronous model

That was a real challenge since everything was new to me and I had to learn all these technologies at the same time. The challenge was accepted 💪 Here, I wanted to share my experience on building ChessHub.io and try to summarize some of the mistakes I made. Hopefully this will help someone..

First of all, let me begin with the positive parts:

* Using Javascript across all the stack is a real advantage: you have to master only one language
* Using JSON across all the stack makes it easy to pass data from one layer to the other. I remember the pain of mapping data with Dozer from the POJO to the DTO to the View and back again, arrrgh!
* Application packaging is much easier than the jar, war, ear files to deploy in a Java app server
* You can (mostly) forget about endless JVM tuning of your Java app server

That said, a stack like Node, Express and Mongo is not suitable for every application and is not intended to replace the good old Java app server backed by a relational database. Here are some use cases where Node JS is a perfect choice:

* Real time data intensive apps with many concurrent users : games, chat, social networks
* System/Application monitoring dashboard 
* Data streaming apps
* Server side proxy

In contrast, Node is not suitable for CPU intensive apps since it is single threaded. Don't use Node to calculate the n<sup>th</sup> fibonacci number! In the same way, MongoDB is not suitable for apps that require transactions across multiple collections[1], in such cases, you can keep the RDBMS you love.

One of the mistakes I made was to think synchronous using NodeJS. Let me show you an example. In ChessHub.io, I want to show a random quote from a chess master on the home page, so here is a pseudo code I wrote in the very first stage:

```javascript
quote = loadRandomQuoteFromDb();
showQuoteOnHomePage(quote);
```

This is actually a blocking snippet since it will wait the database to respond with the quote to be able to continue to the next instruction. When you spend several years thinking synchronous, it is natural to make such a mistake. After investigation, I realized that this way of thinking when using Node is completely wrong. A asynchronous version of this snippet is:

```javascript
loadRandomQuoteFromDb(quote, function() {
    showQuoteOnHomePage(quote);
});
```

In this configuration, if the database take some time to load data, Node can continue serving other requests and when the data is ready, the callback function will be called asynchronously.

That was my retrospective on building ChessHub.io. If you got the same experience, do not hesitate to share your thoughts in comments!

Footnotes:

[1]: Starting from v4, MongoDB provides [ACID transactions](https://www.mongodb.com/transactions) across collections.
