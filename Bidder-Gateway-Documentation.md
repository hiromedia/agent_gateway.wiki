The Bidder Gateway is a service that sits in front of https://github.com/rtbkit 's Agent Configuration Service 
and provides a RESTFul API that masks and extends the later's functionality. It's core 
motivation is to provide an easy way to start and stop bidders through a web app. So, 
what's easier than a RESTful API ?

### Dependencies

* Python 2.5+
* Bottle 0.11 - http://bottlepy.org
* RTBkit http://rtbkit.org/

### Run it!

The following documentation assumes that you have RTBKit demo up and running.
The first thing you need to do is to configure some paths, IPs and ports. So
open the sample.config file and edit :

```
[global]
AGENT_CONFIG_SERVER=http://127.0.0.1:9986
GATEWAY_IP=192.168.10.152
GATEWAY_PORT=8080
BASE_PATH=/home/nemi/workspace/rtb/rtbkit
```

* AGENT_CONFIG_SERVER is where RTBKit's agent configuration service listens to http requests
* GATEWAY_IP is the ip we are binding to
* GATEWAY_PORT is the port we are binding to
* BASE_PATH is RTBKit's base instalation path

Time to run :

```bash
$ cd path/to/biddergateway/
$ ./bidder_gateway.py sample.config
```

If everything worked out you should see something like this:

```bash
$ ./bidder_gateway.py sample.config 
Bottle v0.11.6 server starting up (using WSGIRefServer())...
Listening on http://192.168.10.152:8080/
Hit Ctrl-C to quit.

```

### Extended API 

#### Start method

So in order to start a bidder we need to invoke  start for a given bidder :

$ curl "127.0.0.1:8080/v1/agents/superbidder/start?
executable=bidding_agent_ex&B=/home/nemi/workspace/rtb/rtbkit/sample.bootstrap.json" 
-d @/home/nemi/workspace/rtb/doc/stacks/rtbkit/modules/agent_configuration/config_test.js 
-H "Content-Type: application/json"

Let's take a closer look:

`
127.0.0.1:8080/v1/agents/superbidder/start
`

This means that we are starting a bidder and naming it superbidder, that is the name we'll use
from now on to refer to that specific bidder.

`
?executable=bidding_agent_exB=/home/nemi/workspace/rtb/rtbkit/sample.bootstrap.json
`
This is the query string part of the request and it basically states which executable file to run and
what parameters to use. So this would end up executing this :

`
$ ./bidding_agent -B /home/nemi/workspace/rtb/rtbkit/sample.bootstrap.json
` 

If you paid attention you'll notice that for each (key,value) pair at the query string we appended
-key value to the command line. This has some consequences :

* You can pass as many parameters as you like to your bidder, you only need to add them to the querystring
* Every parameter at bidder needs to be parsed like -param value. Since RTBKit uses boost::program_options this is free.  

Finally :

`
-d @/home/nemi/workspace/rtb/doc/stacks/rtbkit/modules/agent_configuration/config_test.js
`

and

`
-H "Content-Type: application/json
`

This -d param tells curl to to append the data at file config_test.js to the request body and the -H adds
the jsoncontent type header. This is important because we need to tell bottle, which is the underlying
microweb framework that the body is json so he can parse it.

### TODO

* Check if there are issues on the body when bottle parses json that contains escaped characters for regular expressions
* Check if processes are alive at regular intervals and cleanup otherwise
* Integrate against wsgi so that the app can be used through a wsgi server