Turning the gathered requirements into Use Cases will allow for a more in-depth understanding of what the requirements mean and how they might cause classes to interact.

# Use Cases:
* Take out book - Checks if a user can take out another book and then lets the user take an available book from the system, changing the books status to unavailable and adding the book to books the user has taken out.
* Return book - Checks how long the user has had the book taken out for, then lets them return it. If the book was out for longer than allowed or is damaged, the appropriate fees are charged and the user is flagged.
* Request a book - Makes a request tied to the user for a book to be brought in from another library, if possible. Automatically reserves the book for the user and alerts them once it has arrived.
* Reserve a book - Lets the user have a book held for them for up to a week. This can only be done if the book isn't already requested. If the book is requested, the user will be informed and asked if they want to go on the waiting list for the book or not.

# Use Case Descriptions: