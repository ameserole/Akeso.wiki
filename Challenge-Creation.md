# Challenge Creation
There are three main parts to creating a challenge: Challenge Repo Creation, Service Check Creation, and Exploit Creation.  

## Challenge Repo Creation
### gitlab-ci.yml
The first part is creating the actual insecure code once this is done there is a few files used to hook up the repo with the backend queue. The first file is the `.gitlab-ci.yml` file. This describes how to build the Dockerfile with the challenge code. An example can be found in `example_.gitlab-ci.yml`. More info how to create them can be found here: https://docs.gitlab.com/ce/ci/yaml/README.html. It is highly suggested to pull the docker image from a custom repo with as of the Docker image built as possible. This is significantly faster than rebuilding the full image every time CI/CD is started.  

### entry.sh
The `entry.sh` file is used for any file changes that need to be made before running of the tests and starting the `queue.py`. An example `entry.sh` file can be found in `example_entry.sh`.

### queue.py
The `queue.py` is what hooks up the challenge repo with the backend checks. An example `queue.py` can be found in `example_queue.py`. The main thing that changes between each challenge is https://github.com/ameserole/Akeso/blob/master/examples/example_queue.py#L34 which tells the backend queue which challenge it is testing. 
  
## Service Check Creation
All of the service checks are derived from the `ServiceFrame` base class. All derived `ServiceFrame` classes are required to implement two functions. The first is the `checkService` function. This function is used to check if the service is running correctly. The function is required to return `False` if the service is not running correct or `True` if the serivce is running correctly. The other function is `getLogs` this function is used to get any extra logs that the creator may want the user to see. It is currently not fully integrated into the platform at the moment however.  
An example implementation can be found in https://github.com/ameserole/Akeso/blob/master/Akeso/Services/SQLiSimple/SQLiSimple.py 

## Exploit Creation
All of the exploits are derived from the `ExploitFrame` base class. All derived `ExploitFrame` classes are required to implement two functions. The first is the `exploit` function. This function actually executes the exploit against the service. The next function is the `exploitSuccess` function. This function implements the code to make check whether or not the exploit succeeded. It is required to return `True` if the exploit succeeded and `False` if the exploit failed.  
An example implementation can be found in  
https://github.com/ameserole/Akeso/blob/master/Akeso/Exploits/SQLi.py

## Final Integration
The final piece for the backend is to map the challenge to its info in `AttackWorkers.py`. This maps the challenge to their respective service checks and port numbers. The list is `('imageName', 'exploit', 'service', portNumber)`. The `imageName` is the name of the challenge. This can be whatever you want because it is used for logging. The `exploit` is the exploit module name. `service` is the service folder/module name. Finally, the `portNumber` is the port the service is running on.   
The list can be found here https://github.com/ameserole/Akeso/blob/master/Akeso/AttackWorkers.py#L12-L17.