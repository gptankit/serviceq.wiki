## ServiceQ

ServiceQ is a HTTP load balancer and request queue. All incoming HTTP/HTTPS requests are load balanced across multiple endpoints based on an intuitive algorithm and are queued in case of network failures. This provides assurance to clients that the requests will be executed no matter the current state of the system. 

### Configuration

All configurations are handled by file _sq.properties_. The permanent location of this file is /opt/serviceq/config. There are 4 mandatory properties - LISTENER_PORT, PROTO, ENDPOINTS, CONCURRENCY_PEAK. Every property is added in a separate line. To comment out, prefix with #. Keys available and sample values -

<pre>
LISTENER_PORT=5252

PROTO=http (same for http and https)

ENDPOINTS=http://127.0.0.1:8001,http://127.0.0.1:8000

CONCURRENCY_PEAK=2048

ENABLE_DEFERRED_Q=true

DEFERRED_Q_REQUEST_FORMATS=POST /orders,PUT,PATCH,DELETE (ALL for all formats)

OUTGOING_REQUEST_TIMEOUT=300000

CUSTOM_REQUEST_HEADERS=X-Client-IP

CUSTOM_RESPONSE_HEADERS=X-Frame-Options: SAMEORIGIN|X-Content-Type-Options: nosniff

RETRY_GAP=0

ENABLE_GRAFANA_STATS=true

GRAFANA_HOST_PORT=4.3.2.1:2003

ENABLE_PROFILING_FOR=mem (only to be used in dev)
</pre>

### Cluster  State

_n cluster healthy, all nodes up_

Active connections are forwarded to one of the nodes in the cluster. The choice of node is made after consulting with the routing algorithm, which will de described later. The maximum number of active connections are governed by CONCURRENCY_PEAK setting.

_n cluster unhealthy, [1:n-1] nodes down_

Process is same as above, except that the error rate increases, which is stored in a hash set against the unavailable service.

_n cluster unhealthy, n nodes down_

Error rate shoots to 100%, and request is bufferred in a FIFO queue. The bufferred request remain in the queue until any one service is reavailable. If there are active connections being accepted at this point, they are forwarded concurrently to bufferred requests. There is no precedence logic here.

### Deferred Requests

If n out of n nodes are down, the request is queued up. These are forwarded when any one node is available next in FIFO order. Though the system doesn't place restriction, unless asked to, on the kind of requests that can be queued up and forwarded, it is important to note the implications of the same. ServiceQ sends 503 Service Unavailable to the client if all nodes are down. The deferred request behaviour thus becomes desirable, in cases of requests that contain HTTP methods which change the state of the system and client's workflow is not dependant on the response of these requests. So, a fire and forget PUT request when all services were down, will go and update the destination system, albeit at a later point in time. On the other hand, if the client has exited after firing a GET request, and ServiceQ tries to get response on next availability, the result of GET is lost and is an overhead to the system. This should be avoided. The control is provided to the user on whether to enable queueing, what kind of requests can be considered to queue (POST/PUT/PATCH/DELETE with route), and max limit on number of concurrent requests to proxy. The max number of buferred requests are governed by CONCURRENCY_PEAK setting.

### Routing Algorithm

ServiceQ is built to use a combination of randomized and round robin approach to routing. The algorithm selects a random node and tries to forward the request. If this first request fails, then rest of the nodes are selected in round robin manner for a total of 2*n+1 retries, after which error is raised. This, in my opinion, gives a fair chance to all nodes and distributes load within 10% deviation (if we use 'number of servers' as the only metric).