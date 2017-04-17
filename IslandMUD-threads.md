### Static threads:

* One waiting for new users to connect on the main port
* One waiting for new users to connect on the map port
* One main processing thread
* One thread to unload rooms in the background
* One thread for NPCs
* One to dispatch updates to all users

### Variable threads:

* Up to two threads per user:
  * One to recieve that user's input from their main client
  * One to recieve that user's input from their map client