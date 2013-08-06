The Bidder Gateway is a service that sits in front of RTBKit's Agent Configuration Service 
and provides a RESTFul API that masks and extends the later's functionality. It's core 
motivation is to provide an easy way to start and stop bidders through a web app. So, 
what's easier than a RESTful API ?

### Extended API 

Start :

`
$ curl "http://192.168.10.152:8080/v1/agents/superbidder/start?executable=bidding_agent_usmc_ex&a=nemi:saturno&B=/home/nemi/workspace/rtb/rtbkit/sample.bootstrap.json" -d @/home/nemi/workspace/rtb/doc/stacks/rtbkit/modules/agent_configuration/config_test.js -H "Content-Type: application/json"
`

### TODO

* Check if there are issues on the body when bottle parses json that contains escaped characters for regular expressions
* Check if processes are alive at regular intervals and cleanup otherwise
* Integrate against wsgi so that the app can be used through a wsgi server