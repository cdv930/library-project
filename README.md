# library-project
#Library Project for Odin Project Javascript Course

---

## Assignment Overview

Create a small library app. It will display books and details such as author, number of pages, and if the user has read the book. 
It will also allow users to remove or add books from their library.

---

### Required Components

- [ ] Array for storing book objects.
- [ ] Constructor for Book Objects
	- [ ] Book Objects should have book properties such as author <br> title, pages,  and additionally a unique id.
- [ ] Script Function that accepts arguments and creates the book object, and stores it in the book object array.
- [ ] Script function which loops through book object  array and displays each book on the page.
- [ ]  "New Book" button which brings up a form to add a new book by inputing the relevant details into the form.
	 :arrow_right: consider using dialogs and modals using ```<dialog>``` tag.
	 :arrow_right:also make sure to consider ```event.preventDefault();``` to avoid trouble when a user submits their form.
	 :arrow_right: See [Prevent Default Documentation](https://developer.mozilla.org/en-US/docs/Web/API/Event/preventDefault).
- [ ] Add a button on each book's display to remove the book from the library.
		:arrow_right:Consider adding data-attribute that corresponds to the book objects unique id.
- [ ] Add a button on each book's display to remove the book from the library.
	:arrow_right:Consider adding data-attribute that corresponds to the book objects unique id.
- [ ] Add a button to change the read status of a book.
		:arrow_right:It will be necessary to create a book prototype function that toggles a book instance's read status.

---
  
#### Notes:

- Generate unique id with ```crypto.randomUUID()```
- Logic for book structures which hold information and user display logic should be seperate

  
