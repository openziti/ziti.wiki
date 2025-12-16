So you're having an issue with an OpenZiti Controller or Router. You want to dig into the problem yourself, or ask for help. What information is available:

## Logs

First place to look should be the logs. Look for:

1. error messages
2. message patterns quickly repeating
3. panics or other abnormal termination

If asking for help, please post anything you've already isolated from the log file, and as much of the log as you're comfortable sharing. 

## Stack Dumps

Often problems can be seen by looking at what the program is doing internally. This can be collected in two ways:

1. `ziti agent stack`
    1. This will emit the stack and leave the program running
    1. You may need to use `sudo`, as it must be run as the same user, or root as the target application
    1. Only works with OpenZiti applications
1. `ziti fabric inspect stackdump <app regex>`
    1. Requests stackdump via the controller you're currently logged into.
    1. `ziti fabric inspect stackdump '*' -f` will get stackdumps from all connected controllers and routers and store them one per file
1. `kill -3 <pid>` 
    1. This will terminate the application and have it emit the stack to stdout before it terminates.
    1. Works on any Go application

If you're debugging the stack dump yourself, the (Goroutine Analyzer)[https://github.com/openziti/goroutine-analyzer) can be helpful.

## pprof

If you're having memory or cpu issues, gathering pprofs can be helpful. As above, note that `ziti agent` may need to be run with `sudo`.

1. `ziti agent pprof-heap`
    1. emits a heap pprof
    2. Example use: `ziti agent pprof-heap -p 1234 > router.pprof`
2. `ziti agent pprof-cpu`
    1. emits a cpu pprof
    2. Will gather data for 30s before emitting the pprof
    3. Example use: `ziti agent pprof-cpu -t controller > ctrl.pprof`

To analyze pprofs, use `go tool pprof -http :<some port> <path to pprof file>`.

