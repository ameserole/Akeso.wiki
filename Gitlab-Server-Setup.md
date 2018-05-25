# Gitlab Server Setup

## Install Gitlab
First setup the Gitlab Community Edition server the installation instructions can be found here: https://about.gitlab.com/installation/.  
Our implemenation used Ubuntu 16.04 but other flavors of linux will most likely work. Gitlab also has suggested requirements here: https://docs.gitlab.com/ce/install/requirements.html.  
Many Gitlab configuration settings can be found here: https://docs.gitlab.com/omnibus/settings/configuration.html  
Including how to enable HTTPS: https://docs.gitlab.com/omnibus/settings/nginx.html#enable-https

## Gitlab Adminstration
To make the platform more competition friendly users should not be able to see the commits that other competitors are making. In order to do this there are some Administrative settings that need to be made.  
To harden your gitlab instance and to keep all user commits and repositories separate from each other the following options are suggestions under admin settings: 
1. Set `Default project visibility`, `Default snippet visibility`, and `Default group visibility` to private. 
2. For `Restricted visibility levels` check the `Internal` and `Public` boxes.
    - This forces all new repositories to be private.
3. Set default projects limit to the number of challenges that you have.
4. Uncheck `Sign-up enabled` to only allow users you have created to log on.  
  
  
To further keep all user commits and repositories separate from each other the following options are suggested for the permissions under general settings for each challenge repository:
1. Set `Project visibility` to `Internal`
2. Set `Issues`, `Merge Requests`, `Pipelines`, `Wiki`, and `Snippets` to `Only Project Members`
3. Set `Repository` to `Everyone With Access`
4. Turn off `Git Large File Storage`  