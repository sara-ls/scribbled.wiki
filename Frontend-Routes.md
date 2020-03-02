Components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    *  Main Content Component
    * `Footer`

The following routes, defined in App, will render components between NavBar and Footer.

* `/`
  * `HomePage`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/docs`
  * `DocumentsIndex`
    * `DocumentsIndexItem`
* `/docs/new`
  * `DocumentForm`
* `/docs/:docId`
  * `DocumentShow`
* `/docs/:docId/edit`
  * `DocumentForm`