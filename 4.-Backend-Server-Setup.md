# Backend Server Setup
## Attack Workers
The Backend Server is a few python workers that communicate using RabbitMQ and Gitlabs CI/CD workers. The original implementation can be found here: https://github.com/ameserole/Defense-Lab. Using Gitlab's CI/CD simplified the whole thing by allowing the backend to just be reduced down to the AttackWorkers and Service/Exploit code. The current implementation can be found under `defense`.

**NOTE:** It is highly suggested to install the backend on a separate server from the server hosting Gitlab.  

There are a couple scripts that will setup and run the backend code. The `setup.sh` script installs all of the dependencies and `start.sh` starts up the Rabbitmq container and the `DefenseLab.py` script.  

## Gitlab Runners  
To setup the Gitlab CI workers follow Gitlab's Docs: https://docs.gitlab.com/ce/ci/quick_start/
The installation guide can be found here: https://docs.gitlab.com/runner/install/linux-repository.html  
The setup guid can be found here: https://docs.gitlab.com/runner/register/

The suggested installation for runners is:  
```
sudo gitlab-runner register --url "<url>" --registration-token "<token>" --description "runner" --executor "docker" --docker-image ubuntu:latest
```
and when prompted `Whether to lock Runner to current project [true/false]:` respond with `false`.  

To allow for more than one runner to run at a time modify the value of `concurrent = 1` in the  
`/etc/gitlab-runner/config.toml` file to the number of concurrent runners you are willing to have.
