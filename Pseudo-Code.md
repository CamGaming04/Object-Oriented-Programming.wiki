# User
## Log In
IF inputAccountName = AccountName AND inputPassword = Password

   CALLOUT "User UserID is logged in"

ELSE

   CALLOUT "Account Name or Password input incorrectly"
## Take Out Book
## Reserve Book
## Return Book
# Librarian
## Promote User
# Admin
## Promote User
# Book
## Overdue Charges
# General
## Create User
 INT location

 STR forename

 STR surname

 STR password

 COUT "Enter Forname"

 CIN forename

 COUT "Enter Surname"

 CIN surname

 COUT "Enter Password"

 CIN password

 user@location->LogIn(accountName, password, userID)

 location += 1