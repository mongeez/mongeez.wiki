### Why mongeez?
mongeez allows you to manage change of your mongo documents and propagate these changes in sync with your code changes when you perform deployments.

### What does mongeez do?
* It allows you to group mongoDB changes using javascript syntax into changesets in an xml file
* It allows you to check in your code & changeset in the same commit, ensuring that all other users get the code and db changes in the same update
* It only ever runs a changescript once in any environment

### How it works
* On first ever execution it creates a collection in your database called mongeez
* Everytime mongeez runs, it iterates through all changesets, only executing those that have not been executed previously.
* The first time it comes across a changeset that has not been executed:
    * Executes the changeset
    * Adds the changeset details to the mongeez collection
* On subsequent executions, it won’t execute anything it finds in the mongeez collection, it only executes the newly added changesets
