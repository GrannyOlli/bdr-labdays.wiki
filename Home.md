


# Setuo minishift and Eclipse Che

## Installation


follow https://docs.okd.io/latest/minishift/getting-started/preparing-to-install.html

## Configuration

$ minishift config set memory 6G
$ minishift addons enable che
$ minishift addons enable admin-user
$ minishift addons enable registry-route

config change is only applied after minishift delete, minishift start
addons will be enabled after minishift start or minishift addons apply …


## Create Workspace and open sample project
http://che-mini-che.192.x.x.x.nip.io/
Open minishift console: $ minishift console
login as developer
change to mini-che project
click on the http://che-mini-che… link

in the new workspace wizard enter a name, select stack ‘Blank’, click Create&Open

After Che has finished loading the workspace use Workspace/Import Project/Version Control/GIT/URL: https://github.com/GrannyOlli/bdr-labdays.git
 
