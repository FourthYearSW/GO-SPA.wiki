## Testing Method
Throughout the development of the application, we tested the parts of the code we were working on to make sure they were working as expected. New features were developed on a new branch as part of our 'Feature Branching' method. Only when a feature was working correctly would it be merged with the main code. 

_Example of Testing when retrieving comments from the database_
```GO
for i := 0; i < len(comments); i++ {
println(comments[i].Comment)
}
```