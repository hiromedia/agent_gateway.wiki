The Agent Gateway is a service that sits in front of https://github.com/rtbkit 's Agent Configuration Service 
and provides a RESTFul API that masks and extends the later's functionality. It's core 
motivation is to provide an easy way to start and stop agents through a web app. So, 
what's easier than a RESTful API ?

### Dependencies

* Python 2.5+
* Bottle 0.11 - http://bottlepy.org
* RTBkit http://rtbkit.org/

### Run it!

The following documentation assumes that you have RTBKit demo up and running.
The first thing you need to do is to configure some paths, IPs and ports. 

### References for example

<tt>Server: openrtb-usor.hiro.tv</tt>

So open the /home/rtbkit/prod/rtb/configs/agent_gateway.config file and edit :

```
[global]
AGENT_CONFIG_SERVER=http://openrtb-usor.hiro.tv:9986
GATEWAY_IP=0.0.0.0
GATEWAY_PORT=9988
BASE_PATH=/home/rtbkit/prod/rtb
```

* AGENT_CONFIG_SERVER is where RTBKit's agent configuration service listens to http requests
* GATEWAY_IP is the ip we are binding to
* GATEWAY_PORT is the port we are binding to
* BASE_PATH is RTBKit's base instalation path

Time to run :

```bash
$ cd /home/rtbkit/workspace/agent_gateway/
$ ./agent_gateway.py /home/rtbkit/prod/rtb/configs/agent_gateway.config
```

If everything worked out you should see something like this:

```bash
$ ./agent_gateway.py /home/rtbkit/prod/rtb/configs/agent_gateway.config 
Bottle v0.11.6 server starting up (using WSGIRefServer())...
Listening on http://openrtb-usor.hiro.tv:9988/
Hit Ctrl-C to quit.

```
```bash
logs:
ls -ltr /home/rtbkit/prod/rtb/logs/
```
Now listing all hidden files in that directory should show you this :

```bash
$ ls -la
total 44
drwxr-xr-x 6 nemi nemi 4096 Aug  6 16:36 .
drwxrwxr-x 6 nemi nemi 4096 Aug  6 15:01 ..
-rw-rw-r-- 1 nemi nemi 4196 Aug  7 09:23 agent_gateway.log
-rwxrwxr-x 1 nemi nemi  134 Aug  6 16:17 agent_gateway.py
drwxrwxr-x 2 nemi nemi 4096 Aug  7 09:23 agentgw
drwxrwxr-x 2 nemi nemi 4096 Aug  6 16:32 .agents
drwxrwxr-x 2 nemi nemi 4096 Aug  6 16:24 .config
drwxrwxr-x 8 nemi nemi 4096 Aug  6 16:37 .git
-rw-rw-r-- 1 nemi nemi   30 Aug  6 16:36 .gitignore
-rw-rw-r-- 1 nemi nemi  137 Aug  6 16:19 sample.config
```

So lets talk about this :

* agent_gateway.log is the log file for the application
* .agents is a hidden directory that contains a pickle file for each started agent (we'll get to that later)
* .config is a hidden directory that contains a json file with the agent's configuration (we'll get to that later too)
 
***

### Extended API 

#### Start callback : /v1/agents/\<agent\>/start (POST)

So in order to start a agent we need to invoke  start for a given agent :

```bash
$ curl "127.0.0.1:8080/v1/agents/superagent/start?
executable=bidding_agent_ex&N=superagent&B=/path/to/rtbkit/sample.bootstrap.json" 
-d @/path/to/config_test.js 
-H "Content-Type: application/json"
```

Let's take a closer look:

```bash
127.0.0.1:8080/v1/agents/superagent/start
```

This means that we are starting a agent and naming it superagent, that is the name we'll use
from now on to refer to that specific agent. If you did your homework you know that when you 
start a agent, it sends it's configuration to the agent configuration service, and the later
saves the configuration under agents/[agent_name]_[process_id]. Well the agent gateway 
abstracts you from that. If you named it superagent you'll be able to access to it's configuration
using that exact name. **The only thing you need to do is to add the N key to the querystring**
**and set it to the same name of the agent you are starting.** This is causes the -N param to be
passed when executing the agent

```bash
?executable=bidding_agent_ex&N=superagent&B=/path/to/rtbkit/sample.bootstrap.json
```

This is the query string part of the request and it basically states which executable file to run and
what parameters to use. So this would end up executing this :

```bash
$ ./bidding_agent_ex -N superagent -B /path/to/rtbkit/sample.bootstrap.json
```

If you paid attention you'll notice that for each (key,value) pair at the query string we appended
-key value to the command line. This has some consequences :

* You can pass as many parameters as you like to your agent, you only need to add them to the querystring
* Every parameter at agent needs to be parsed like -param value. Since RTBKit uses boost::program_options this is free.  

Finally :

```bash
-d @/path/to/config_test.js
```

and

```bash
-H "Content-Type: application/json"
```

This -d param tells **curl** to to append the data at file config_test.js to the request body and the -H adds
the jsoncontent type header. This is important because we need to tell bottle, which is the underlying
microweb framework, that the body is in json format so he can parse it.

So, you might be wondering what this config_test.js has. It's the agent configuration, ie :
```json
{
    "account": ["nemi","saturno"],
    "bidControl" : {
         "fixedBidCpmInMicros" : 5,
         "type" : "RELAY"
    },
    "exchangeFilter": {
        "include": ["rubicon"],
        "exclude": []
    },
    "segmentFilter": {
        "channels": {
            "include": ["tech", "men", "guns"],
            "exclude": ["porn"],
            "applyToExchanges": {
                "include" : ["rubicon"]
            }
        }
    },
    "augmentations": {
        "frequency-cap-ex": {
            "required": true,
            "config": {
                "maxPerDay": 10
            },
            "filters":{
                "include":["pass-frequency-cap-ex"],
                "exclude":[]
            }
        }
    },
    "bidProbability": 0.1,
    "maxInFlight": 10,
    "minTimeAvailableMs": 50,
    "externalId": 456,
    "creatives": [{
        "id": 1,
        "name": "creativo1",
        "width": 300,
        "height": 250,
        "providerConfig": {
            "rubicon": {
                "attributes": ["alcohol"],
                "markup": "<tag saraza />",
                "size_id": 33
            }
        }
    }]
}
```
 
Actually this is what really gets executed :

```bash
$ nohup ./bidding_agent_ex -N superagent -B /path/to/rtbkit/sample.bootstrap.json -f .config/agent_conf.json \
  > /path/to/rtbkit/logs/agent_superagent_%d.%m.%Y_%H.%M.%S.log &
```

The reason for nohupping is that in case the agent gateway crashes we still want our agents to keep
running.


### The protocol between a agent and the agent gateway

* agent must provide a -f option as a CLI parameter that takes the name of a file with the json 
configuration. This is because when you request a 'agent start' the gateway will save the json
body into a file in the .config directory and the call the agent with -f .config/agent_conf.json.
This way the agent configuration is made available to the agent. 
* The second thing is that the agent **MUST** print it's process id to std::out or std::err in the following format as soon as it starts:
```bash
pid:1234
```
where 1234 is the process id. This way the gateway can get the agent pid and map it internally.
This is needed because the process is nohup'ed and thus the process id that the python receives when
executing : 
```python
proc = subprocess.Popen(
            ' '.join(exe), 
            cwd=exec_base_path,        
            shell=True, 
            close_fds=True,
            stdout=log_file)
```
is the nohup pid, not the actual agent process pid. That is way the agent gateway looks for a line that
matches the following regular expression : ***pid:(?P\<pid\>\d+)***

##### Result codes

Each request that is answered by the Agent Gateway that contains a body is of JSON type
and follows the format :

```json
{
    "resultCode"        :    1,
    "resultDescription" :   "a descrption"
}
```

json result code | json description               | HTTP result code
-----------------|--------------------------------|-----------------
0                | ok                             | 200
1                | agent already started          | 500
2                | unable to pickle configuration | 500
3                | error executing agent          | 500
4                | unable to find pid             | 500
5                | process id lost                | 500
6                | unable to create config file   | 500

* 0 : success
* 1 : an agent with that name is already running
* 2 : we failed to pickle the process configuration
* 3 : something went wrong when executing
* 4 : unable to read the pid from the log file check out : https://github.com/USMediaConsulting/agent_gateway/wiki/Agent-Gateway-Documentation#the-protocol-between-a-agent-and-the-agent-gateway
* 5 : the process started but aborted in less than one second, this usually happens when the json is not correct
* 6 : unable to create the file that saves the json body

#####You shall not craaaaash! (Gandalf style)
Or maybe you shall . But if the gateway crashes you will be able to relaunch it and not loose
all the information related to the agents you previously launched. What happens when you 
start a agent is that all the info including the process id are pickled (check out python pickle) 
in the .bidders directory so that when restarted you can get all that info.


#### Stop callback : /v1/agents/\<agent\>/stop (POST)

To stop a agent we need to invoke the stop callback

```bash
$ curl "127.0.0.1:8080/v1/agents/superagent/stop?signal=15" -d "{}"
```
What happens behind is that the gateway maps the name to a process id, let's say 1234, and
the sends the signal to the agent like this :

```bash
$ kill -15 1234
```

##### Result codes

json result code | json description               | HTTP result code
-----------------|--------------------------------|-----------------
0                | ok                             | 200
1                | bidder not running             | 404
2                | unable to kill process         | 500
3                | unable to delete pickled  data | 500

* 0 : success
* 1 : the bidder bidder is unknown
* 2 : failed to send the signal to the process
* 3 : the pickled configuration for the process could not be deleted

#### Status callback : /v1/agents/\<agent\>/status (GET)

If you want to retrieve the status of a given agent :

```bash
$ curl "127.0.0.1:8080/v1/agents/superagent/status"
```

In case the agent has aborted, it will clean up the internal state.

##### Result codes

json result code | json description               | HTTP result code
-----------------|--------------------------------|-----------------
0                | up                             | 200
1                | down                           | 404
2                | process id lost                | 500

* 0 : the agent is up and running
* 1 : the agent is unknown
* 2 : the agent is known but is down and will be deleted from the internal mapping

***

### Agent Configuration Service (AGS) API redirects

As the header says, for all the AGS callbacks you get a 302 response with the url transformed into 
the RTBKit's internal name representation. Ie:

```bash
curl -L -v 127.0.0.1:8080/v1/agents/superagent/config
* About to connect() to 127.0.0.1 port 8080 (#0)
*   Trying 127.0.0.1...
* connected
* Connected to 127.0.0.1 (127.0.0.1) port 8080 (#0)
> GET /v1/agents/superagent/config HTTP/1.1
> User-Agent: curl/7.27.0-DEV
> Host: 127.0.0.1:8080
> Accept: */*
> 
* HTTP 1.0, assume close after body
< HTTP/1.0 302 Found
< Date: Wed, 07 Aug 2013 17:20:06 GMT
< Server: WSGIServer/0.1 Python/2.7.3
< Content-Length: 0
< Location: http://127.0.0.1:9986/v1/agents/superagent_1234/config
< Content-Type: text/html; charset=UTF-8
< 
* Closing connection #0
* Issue another request to this URL: 'http://127.0.0.1:9986/v1/agents/superagent_1234/config'
* About to connect() to 127.0.0.1 port 9986 (#0)
*   Trying 127.0.0.1...
* connected
* Connected to 127.0.0.1 (127.0.0.1) port 9986 (#0)
> GET /v1/agents/superagent_1234/config HTTP/1.0
> User-Agent: curl/7.27.0-DEV
> Host: 127.0.0.1:9986
> Accept: */*
> 
< HTTP/1.1 200 OK
< Content-Type: application/json
< Content-Length: 2431
< Connection: Keep-Alive
< 
{
   "account" : [ "parent", "child" ],
   "augmentations" : {
      "frequency-cap-ex" : {
         "config" : {
            "maxPerDay" : 6
         },
         "filters" : {
            "exclude" : [],
            "include" : [ "pass-frequency-cap-ex" ]
         },
         "required" : true
      }
   }

... more config ...

}
* Connection #0 to host 127.0.0.1 left intact
* Closing connection #0
```

So as you can see you requested :

```
127.0.0.1:8080/v1/agents/superagent/config
```

and got redirected to :

```
127.0.0.1:9986/v1/agents/superagent_1234/config
```

#### Redirect callback list

* /v1/agents (GET)
* /v1/agents/\<name\>/config (POST/GET)
* /v1/agents/\<name\>/heartbeat (POST)
* /v1/agents/all (GET)

##### Result codes

When replying with a 302 no body will be included, otherwise if the
agent gateway is unable to map the id into the internal RTBKit id
it will reply with a 404 with a JSON body as the stop method.

json result code | json description               | HTTP result code
-----------------|--------------------------------|-----------------
1                | unable to map                  | 404


### TODO

* Troubleshooting guide
* Check if there are issues on the body when bottle parses json that contains escaped characters for regular expressions
* Integrate against wsgi so that the app can be used through a wsgi server