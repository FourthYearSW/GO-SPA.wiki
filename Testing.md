# Testing Method For Application
Throughout the development of the application, we tested the parts of the code we were working on to make sure they were working as expected. New features were developed on a new branch as part of our 'Feature Branching' method. Only when a feature was working correctly would it be merged with the main code. 

_Example of serverside Testing when retrieving comments from the database_
```GO
for i := 0; i < len(comments); i++ {
    println(comments[i].Comment)
}
```
The above prints to serverside console the details retrieved from the remote database.

_Example of client side testing using Vanilla Javascript_
```
console.log(result)
```
This will print to Jconsole, the details of the result object being returned in json format from the server

## Testing Comment Post Concurrency
To test whether the application could handle multiple comments sent at the same time, all four of us connected to the website on different machines and sent comments at the same time. We observed the result to make sure everything worked as was supposed to. 

## Browser testing 
As part of our approach to our project testing efforts, we ensured that that our application could run on multiple browsers;
* Chrome
* Firefox
* Microsoft Edge 