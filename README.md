# Serving Containers with Load-Balancing the easy way

This was a weekend-exploration to find the simplest way to distribute and serve web services on a single node.
Most of my inspiration was drawn from this wonderful post: [You Don’t Need $1MM for a Distributed System](https://medium.com/@dan.ellis/you-dont-need-1mm-for-a-distributed-system-70901d4741e1).

## Building the container
The web service randomly generates a prime number using Go std lib: `crypto/rand`. The web service has a single endpoint and returns a random prime number in 10ms (median).

## HTTP Service Performance 
I benchmarked the HTTP response times and failure rates using Apache Benchmark (`ab`) and here's the report for 10**6 requests made:
![Go HTTP Service - Performance](./images/http_service_perf.png)


## Container memory usage 
This is the memory usage while being benchmarked for all the running containers:
![Go Containers](./images/container_mem_usage.png)

## Spawn multiple containers and serve through NGINX
- Spawn multiple containers using the command:
```shell
    for i in $(seq 1 10); do docker run -d -P prime-generator:latest; done
```
- Fetch the IP Address and port for all running containers and paste into your NGINX config
```shell
for i in $(docker ps -q); do docker port $i | cut -d" " -f 3 | awk '{print "server " $0 ";"}'; done
```

## Next Steps:
- Add auto-scaling without resorting to K8s trickery
- Monitoring w/ health-checks on each container and tracking in unified UI


