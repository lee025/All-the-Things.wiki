Our components are organized as follows:
* `Root`
   * `App`
      * `NavBar`
      * (main component goes here)
      * `Footer`

The following routes defined will render components between `Navbar` and `Footer`:

* `/login`
     * `SessionForm`
* `/signup`
     * `SessionForm`    



* `/lists/new`
    * `ListForm`
* `/lists/:listId`
    * `ListShow`
* `/lists/:listId/edit`
    * `ListForm`
* `/lists/index`
    * `ListIndex`    



* `/tasks/new`
    * `TaskForm`
* `/tasks/taskId`
    * `ListShow`
* `/tasks/:taskId/edit`
    * `TaskForm`    
    


* `/tags/new`
    * `TagForm`
* `/tags/tagId`
    * `TagShow`
* `/tags/:tagId/edit`
    * `TagForm`

