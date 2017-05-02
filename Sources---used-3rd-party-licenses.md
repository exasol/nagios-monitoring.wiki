# Sources
All sources to create the docker image can be found on GitHub (https://github.com/EXASOL/nagios-monitoring).
If you want to build the container from scratch you can do by using the following lines:
```
git clone https://github.com/EXASOL/nagios-monitoring
docker build -t exasol/nagios-monitoring:latest -f Dockerfile .
```

# Used 3rd party plugins
* check_hp: http://www.crowdedplace.com/category/check_hp/
* check_openmanage: http://folk.uio.no/trondham/software/check_openmanage.html
* [Fujitsu Software ServerViewSuite Nagios-Core-Plugin](https://raw.githubusercontent.com/EXASOL/nagios-monitoring/master/opt/fujitsu/ServerViewSuite/nagios/README.txt)