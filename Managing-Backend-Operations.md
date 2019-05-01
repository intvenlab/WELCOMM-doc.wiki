# Overview: 
Welcomm backend relies on following process. 
* Flask server running on port 5000
* Nginx web server running on port 80. Nginx serves as a reverse proxy. 

## Maintenance script:

We have created a script to: 

1. clean up log files that may have build up for a while 
1. restart nginx server (or start again if not running) 
1. restart flask server (or start again if not running) 

Script is located at ``` /home/amref/maintain.sh ```

### Invocation 
* To do all things above (clean up log files, restart nginx, and restart flask) 
```console
/bin/bash maintain.sh -a 
```
* Clean up the log files only 
```console
/bin/bash maintain.sh -l 
```

* Start/restart nginx server only 
```console
/bin/bash maintain.sh -n 
```

* Start/restart flask server only 
```console
/bin/bash maintain.sh -f
```

## Flask Server:
Backend application is written in python and uses a popular python web framework called flask. All the necessary files are located under directory ```/home/amref/mmelc-flask```
* Flask server can be manually restarted from this directory by running ``` /bin/bash runflask.sh ```
* In order to find out whether or not flask server is running, you may run following command and see if it shows any output on the screen. 
```console
ps -ef | grep flask
```
if the server is running, you would see an output similar to following. If no output is shown, server may be down and you may want to run either (1) provided maintain.sh script, or (2) command shared above. 

```
amref    28560 28467  0 05:39 pts/0    00:00:00 grep --color=auto flask
amref    30106 26632  0 Mar29 pts/1    00:00:00 sh runflask.sh
amref    30107 30106  0 Mar29 pts/1    00:00:00 /usr/bin/python /usr/local/bin/flask run --host=0.0.0.0 --port=8081
amref    30110 30107  0 Mar29 pts/1    01:52:40 /usr/bin/python /usr/local/bin/flask run --host=0.0.0.0 --port=8081

```

