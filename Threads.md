## IslandMUD threads

### Static threads:

* One waiting for new users to connect
* One main processing thread
* One to dispatch output text and map updates to all users

### Variable threads:

* One per user to recieve that user's input from their main client
* One per user to recieve that user's input from their map client