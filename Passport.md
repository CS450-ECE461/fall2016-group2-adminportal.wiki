This overview of Passport is directly referencing Dr. Hills tutorial here at [Tutorial](https://github.com/onehilltech/blueprint/wiki/Tutorials:Authentication:Session). You should be looking at both wiki pages as you go through.

Configure to support sessions:

This is the section that is developed to handle putting the token in a session and then pulling it out. This is done by serializing the data and putting it in the session and then deserializing and pulling it out whenever you need it. In Dr. Hill’s example he uses a basic user in this because the database is stored locally and is being serialized by it’s property id. Because we are using a separate database for our program we do not need to do that. Instead we can pass in the token and simply request it back. We also have to define what the session is. 

Enable Authentication Strategy in Passport.js:

This is the major difference between Dr. Hill’s example and what we need to implement. This method does the initial work of authenticating a login and sending the token to be saved. When the app initializes the method authorize gets defined. Then whenever we call authenticate this is the method that is called.

The thing is it requires a strategy to do the authentication. In Dr. Hill’s example he takes advantage of the fact that his database is local and just calls the command on the database to find the user that matches the provided username and password. In our case we have make a call to the database here and make sure the provided username(soon to be email) and password are correct. If they are there will be a token given to us and we need to store it in the session. This is done using the done method. This method takes 3 parameters, an err, the return value, and extra info. If there is no err you return null. It is also important to note that err in this case is implying a server error and not something like invalid credentials or not eligible user. If you checkout passport.js documentation this is explained further.

Define Authentication Routes:
Here we pretty much take Dr. Hill’s code word for word. What is happening is we are calling the passport authorize function and telling it to use the local strategy. Then the second part states if the login fails to redirect back to the login screen. You can use other parts her including flash messages that will tell the user what happened. This is all covered in the passport.js documentation as well. Also worth noting they also demonstrate within the documentation how to create a new unique function to perform after authentication process. This is probably how we will want to try to handle the errors from invalid credentials and the like.

Define Authentication Controller:
As explained in Dr. Hill’s  example the controller method is called if the service makes it through authentication. It also is important to note that Dr. Hill’s logout function is also within this controller. As you can see before logging out he calls req.logout (). This is what deletes the token from the session.

Protect routes on the application:
This is what the entire process is all about. Now that we have set up our sessions and stored our token we need to use it. This is done by creating a method that will check to see if the token exists and matches the value it should using req.isAuthenticated(). From there it will return whatever is next. If not it will redirect back to login. It may be possible to write different versions of this method for specific routes to check things like role permissions and such. Then once you have your function written you just put the use statement in before you do anything else. 

This is just a brief explanation of what each part actually does and an overview of how ours will be different. If you need a better explanation of anything or an overview of what the entire process looks like let me know.