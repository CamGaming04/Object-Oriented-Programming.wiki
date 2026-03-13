Turning the gathered requirements into Use Cases will allow for a more in-depth understanding of what the requirements mean and how they might cause classes to interact.

# Use Cases:
* Log In - Allows for the user to input their Account Name, checks that account exists, and then allows for them to put in their Password. If both match what is in the system, the user is successfully logged in and can perform other actions.
* Create Account - Allows for a user without an account to create one. By inputting their name and password, the system can create an Account Name and ID for them, giving them everything that they need to log in and use the system. By not letting the user choose their Account Name, it ensures that their will be no overlap or inappropriate names input.
* Take out book - Checks if a user can take out another book and then lets the user take an available book from the system, changing the books status to unavailable and adding the book to books the user has taken out.
* Return book - Checks how long the user has had the book taken out for, then lets them return it. If the book was out for longer than allowed or is damaged, the appropriate fees are charged and the user is flagged.
* Request a book - Makes a request tied to the user for a book to be brought in from another library, if possible. Automatically reserves the book for the user and alerts them once it has arrived.
* Reserve a book - Lets the user have a book held for them for up to a week. This can only be done if the book isn't already requested. If the book is requested, the user will be informed and asked if they want to go on the waiting list for the book or not.
* Promote a user - Lets Librarians promote Users into a Librarian. Also allows for Admins to Promote Users or Librarians to either a Librarian or an Admin.
* Log Out - Logs the user out so their account can no longer be accessed or updated, and allows for a new user to Log In.

# Use Case Descriptions:
## Log In:
* 
* System asks the User to input their Account Name
* User inputs their Account Name
* System checks input Account Name against all Users and if it is, asks User to input their Password
* User inputs their Password
* System checks input Password matches the Password of the Account they inputted, and if it does, logs the User in
## Create Account:
* 
* System asks User to input their Forename
* User inputs their Forename
* System stores Forename and asks user to input their Surname
* User inputs their Surname
* System stores Surname and asks user to input their Password
* User inputs their Password
* System stores Password and creates a User using this information
## Take Out Book:
* 
* System asks User what book they are searching for
* User inputs book title, author or genre
* System shows all books that match or include the input
* User chooses the book
* System checks book is available
* 
* System checks that User can take out another book and asks user to input their account details
* User inputs account details
* System lets User take out book, informing them how long they have the book for and stores relevant information in the System
# Use Case Diagram
<img width="601" height="287" alt="Library System Use Case" src="https://github.com/user-attachments/assets/26e4ffcc-f840-43cc-85d8-8246d3d14a88" />

