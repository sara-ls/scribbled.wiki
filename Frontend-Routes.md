Components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * `Modal`
      * `SessionForm`
    *  Main Content Component
    * `Footer`

The following routes, defined in App, will render components between NavBar and Footer.

* `/`
  * `Home`
* `/splash`
  * `Splash`
* `/docs`
  * `DocumentsIndex`
    * `DocumentsIndexItem`
* `/docs/new`
  * `DocumentForm`
* `/docs/:docId`
  * `DocumentShow`
* `/docs/:docId/edit`
  * `DocumentForm`
* `/books`
  * `BooksIndex`
    * `BooksIndexItem`
* `/books/:bookId`
  * `BooksShow`
    * `BookReviews`