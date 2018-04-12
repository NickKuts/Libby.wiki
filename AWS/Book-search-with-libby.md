Book info

Book info intent is the intent which handles the search calls made by the user. First user can search with a search term. Search term can be a part of the book title, author name or book’s subject. Libby searches books from Finna API and finds some number of books. This number is most of the time pretty big if the user doesn’t give a full name of the book as a search term. If the result count is bigger than five, Libby asks more information about the book. Otherwise it lists all the libraries where the user can find the books found. User can give more information of the book by starting the next phrase with: *“The book was published…”.*

End of the phrase gives the search parameters. By saying only a year, libby searches for books published that year. User can also search books published *after* some year, *before* some year or *between* a year *and* another year. If still too many books are found, user can give the author also as a search parameter. This feature is still in development and is not yet implemented.

Some example phrases:

*Find computer science books*

*Find mathematics books*

*Find creative computer graphics book*

*The book was published 1996*

*The book was published after 2010*

*The book was published before 2010*

*The book was published between 2000 and 2012*

Here is some API calls which are used or could be useful in the future:

**authors**

Finds all the authors of a book. We can use this to find a specific book or get the author(s) of a specific book if it’s already found.

**buildings**

Finds all the buildings(libraries) where the book is located in.

**callNumbers**

One of the most useful calls for Libby but doesn’t work at the moment because of a bug on the Finna API side. Could find the shelf number/location where the book is located in.

**cleanIsbn**

Returns ISBN of the book. Could be useful if a screen is integrated to Libby in some point.

**edition**

Returns the edition number of the book(e.g. 4th edition).

**id**

Returns the unique id of the book. This can be stored in session attributes when the right book is found. Easiest way to find an exact book.

**languages**

Returns the languages of the book. Can be used to found only the books written in english.

**nonPresenterAuthors**

A different way to find author(s) of the book. With this call, it’s easier to filter out the corporate publisher if needed.

**publicationDates**

Returns the different publication dates of the book. Helps to find a specific book if the user knows when the book she is looking for is published.

**publicationFrequency**

Could be useful with magazines. Not a priority feature to add.

**publishers**

Returns publishers of a book. Some users may want to know the publisher of the book.

**subjects**

Returns list of subjects for a book.

**title**

Returns the title of a book.
