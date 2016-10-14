## GOrilla golang toolkit

With powerful ability of remote package management Go language may easily be adopted for efficient web development. Lots of built-in packages in environment handling concurrency mechanism, garbage collection, run-time reflection. Go coding technique allows to design external packages for implementation of different features, and built them in into the go environment.

GOrilla is a set of packages designed for powerful URL routing and dispatching using several techniques such as :

>* Global request variables storing,
* Regular expression usage in routing context,
* Implementation of Remote Procedure Call over HTTP
* transformation of values into structures that is useful with database queries,
* Decrypting and encrypting cookie values with authentication process
* Dealing with sessions
* Implementation of Websockets

Considering the principles and purposes of GOrilla’s packages we can assume that it is toolkit for web development but not a platform. It is a good thing cause along with it we can use other tools such as Macaron, BeeGo, Gin, Revel and many others to implement different features more efficiently.


##Iris golang framework

Iris is a framework that helps to build the background of interactive webapps to GO developers. It was built in March 2016, by Makis Maropoulos and deserve the title - the fastest backend framework for GO. Also it is the one of the most featured GO framework Its contain the bunch of features that very hard to implement using standard net/http go library such as:

>* **Switch between template engines**: Select the way you like to parse your html files, switchable via one-line configuration, read more
* **Typescript**: Auto-compile & Watch your client side code via the typescript plugin
* **Online IDE**: Edit & Compile your client side code when you are not home via the editor plugin
* **Iris Online Control**: Web-based interface to control the basics functionalities of your server via the iriscontrol plugin. (Note that Iris control is still young).
* **Subdomains**: Easy way to express your api via custom and dynamic subdomains
* **Named Path Parameters**: Probably you already know what this means. If not, It's easy to learn about
* **Custom HTTP Errors**: Define your own html templates or plain messages when http errors occur
* **Internationalization**: i18n
* **Bindings**: Need a fast way to convert data from body or form into an object? Take a look here
* **Streaming**: You have only one option when streaming comes into play
* **Middlewares**: Create and\/or use global or per route middleware with Iris' simplicity
* **Sessions**: Sessions provide a secure way to authenticate your clients\/users
* **Realtime**: Realtime is fun when you use websockets
* **Context**: Context is used for storing route params, storing handlers, sharing variables between middleware, render rich content, send files and much more
* **Plugins**: You can inject your own plugins into the Iris framework
* **Full API**: All http methods are supported
* **Party**: Group routes when sharing the same resources or middleware. You Features 17 can organise a party with domains too!
* **Transport Layer Security**: Provide privacy, authenticity and data integrity between your server and the client, you can serve using letsencrypt.org, automatic tls too
* **Multi server instances**: Not only does Iris have a default main server, =you can declare as many as you need
* **Zero configuration**: No need to configure anything for typical usage. Well-structured default configurations everywhere, which you can change with ease.
* **Zero allocations**: Iris generates zero garbage
* **Auto updater**: You're able to turn on the version checker & updater in case you forget to update your iris

###Conclusion

So with comparing GOrilla and Iris we emphasise some characteristics:
**GOrilla** is a toolkit and one level lower in development concept. It could be mixed with the plain go language with no conflicts and issues.
**Iris** is a higher level framework that is very interactive and fast. Also it very featured.

The **Discutir** is interactive web-application were users will share their ideas and minds around particular stories and speed of interactions is very important. Also the variation of features may simplify the implementation of request/provide functionality such as APIs, sockets, sessions, cookies, security and etc.

Based on this conclusion we decide to use **Iris** framework as a basic.