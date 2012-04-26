1. add -no_logging option to start-server command. The wish for this was encountered during some performance testing where logging was going to STDOUT.

2. need a server script that execs the shock-server in the background

3. need a message printed to log if server fails to start or if abruptly terminates
  * verify that required arguments to shock-server are present, if not print message and terminate
  * verify that ports are availaboe
  * verify that mongo is running
  * verify that data dir exists and is writable
  * tell me something useful when I try to start the server as a nonroot user cause shock-server delivers documentation on port 80 and 80 is less than 1000

4. for non root users, should allow config of the port that is used for documentation

5. fix or document inconsistency
  - you can post a new node with just the attributes
  - you can post a new node with just the file
  - you can not put to an existing node just the attributes or file, you must put both.





