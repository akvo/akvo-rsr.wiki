## Develop with the tool chain setup
**If the tool chain have not been setup scroll down**  
If we have the tool chain setup all we need to do is to have two terminals open in scripts/devhelpers and the first for running the devserver:
```shell
$ ./supervisorctl.sh stop rsr_reload && ./supervisorctl.sh stop rsr && ./manage.sh runserver
```
And in the second to compile assets on the fly:
```shell
$ gulp watch
```