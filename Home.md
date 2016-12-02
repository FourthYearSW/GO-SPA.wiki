<img src ="https://github.com/FourthYearSW/GO-SPA/blob/master/resources/gopher.png" align="right"/> <br /><br /><br /><br /><br /><br /> <br />
#**News Discussion Forum** 

**Contributors:**  
* Christy Madden - G00214065
* Andrej Lavrinovic - G00196984
* Will Hogan - G00318460
* Tim Daiber - G00260494


**Module**: Emerging Technologies<br />
**Lecturer:** Dr Ian McLoughlin
<br />
# Introduction
**What is it?**<br />
This is a single page web application designed and built by a team of four. It is a website that retrieves news articles from _The Guardian_ website and creates an anonymous forum where people can have a discussion on the current news story. 

**Why use this application?**<br />
This website provides a fun and hassle free way to read and discuss the latest news anonymously. Using the website means people don't have to sift through endless amounts of articles from many different news outlets. We pick the current top story and deliver it to people free of all other noise and distractions that the original websites create. It also provides the opportunity to have a live discussion with others on the news story by allowing people to post comments on their thoughts and views. The story stays up for a certain amount of time before it is replaced by a new story and a new discussion can begin.

**How to use this application?**<br />
This application works like any other website, once you have the URL you can access the home page. We do the work of getting you the news, you just have to read it and if you feel like it, you can leave a comment or engage in a full discussion with other readers.

**Summary**<br />
In terms of a user, that's all there is to know. If you want to know about the technical specifications and what work went into the project then read on.

# Technical Specification

**Languages**
* Javascript
* GO

**Frameworks**
 * Iris - Go framework
 * Jquery - Javascript framework
 * Bootstrap - CSS framework

**Databases**
 * MongoDB

**Cloud Application Platforms**
 * Heroku
 * mLab

**Integrated Development Environments (IDEs)**
 * Visual Studio Code
 * IntelliJ Idea

**Version Control Software**
 * Git
 * GitHub 

**Collaboration**
 * Slack
 * Google Drive

**Project Management**
 * Zube

**Operating Systems Used**
 * Windows
 * Linux

**Tools**
 * Nano
 * nMap

# Technical Description

**How the application architecture is designed and connected**<br />
This project uses Jquery for the client side, the GO framework Iris for the server and MongoDB for persistent storage. MongoDB is hosted on mLab through the Heroku cloud platform. We use an Heroku account to sign in to mLab. 

<div align="center"><img src ="https://github.com/FourthYearSW/GO-SPA/blob/master/resources/App_Architecture.jpg" height="600" width="800" /></div>

**How we get the Guardian API**<br />
When a user accesses the home page or refreshes the home page then the server uses a GET method to retrieve an article from the Guardian website's API. We are retrieving JSON and storing it into a struct. We then run through the struct using the Range loop to extract the parts of the JSON we need. We extract the latest article, its title and the URL of the article and these get displayed to the user on the home page. The article title, the article text itself and the URL are stored in the database the first time the article is retrieved from The Guardian

**How we post the user comments**<br />
On the home page, there is a text area where the user can enter a comment and post it to the comment section of the page. These comments are sent to the server which in turn are sent to the database and they are tied to the article which they belong to. Comments are retrieved from the database using an ajax call from Jquery. Using this method we are able to display new comments from other users without having to refresh the page.

**How we handle routing**<br />
Routing is a technique used to display different states of content on a single page. When the user navigates to the home page of the application the story is loaded in. When the user posts a comment the application roots to another state and from there the comments can be read and more comments can be posted.

# File Structure

```
Project
|
|----controllers
|    |-- user.go
|    |-- theuser.go
|
|----models
|    |-- article.go
|    |-- comment.go
|    |-- theuser.go
|    |-- user.go
|
|----templates
|    |-- index.html
|
|----main.go
|----README.md
```

## _Note_
The Iris framework considers the 'templates' folder as the root folder. For this reason, all HTML files that are needed for the client side are placed in there.

Iris didn't allow for clear separation of concerns therefore, we had to have our javascript code in our HTML page which is tightly coupled and doesn't allow for a good MVC design.

## Server Side Files<br />
These files are all server side and are used to take care of all the server operations. 


|   GO	|   Description|
|---	|---	|
| main.go| This is the main file for the server. It handles all the GET and POST requests. The functions here handle the API and database operations. It is in this file that the server is started and the port number is set. |
| article.go|This file contains a struct that holds details about the articles|
| comment.go|This file contains a struct that holds details about the comments|

## Client Side Files<br />
These files are on the client side and are used to display information to the user

|HTML|Description|
|---	|---	|
|index.html|The one page that is used to display all information to the user |

## Other Files<br />
There are other files in the project folder such as the README file and the gitignore file. These files are not integral to the project and will not affect the project if removed.

# Database
The application uses MongoDB which is hosted by mLab. The server opens and closes connections to the database when there is a request for information or when information needs to be sent to the database. Data is stored in MongoDB as a 'Document' and these Documents are stored using BSON (binary JSON).

## Document Structure<br />
We have a collection of articles which holds the details of all the articles that have been viewed on the website. We also create a collection for each individual article which stores the ids and comments for that particular article.

**Article Collection Structure** <br />
```JSON

{
    "_id": "partial URL of article",
    "name": "title of article",
    "url": "full URL of article"
}

```

_Example Entry in Article Collection_ 
```JSON

{
    "_id": "law/2016/nov/30/kelloggs-unilever-nestle-child-labour-palm-oil-wilmar-amnesty",
    "name": "Firms such as Kellogg's, Unilever and Nestlé 'use child-labour palm oil'",
    "url": "https://www.theguardian.com/law/2016/nov/30/kelloggs-unilever-nestle-child-labour-palm-oil-wilmar-  amnesty"
}

```

**Individual article Structure** <br />
```JSON

{
    "_id": "unique id",
    "comment": "comment made on particualr article"
}

```

_Example Entry in 'Firms such as Kellogg's, Unilever and Nestlé 'use child-labour palm oil' Collection_ 
```JSON

{
    "_id": "20161130000219",
    "comment": "More bad news about child labour!"
}

```

