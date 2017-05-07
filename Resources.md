# Linux Network Tuning for large numbers of concurrent TCP connections

* setting up servers for high number of concurrent connections:
    * https://github.com/pinterest/bender
    * http://www.nateware.com/linux-network-tuning-for-2013.html#.WQ5KKnUrIeZ
    * Ejabberd setup to support 2M+ connections per server & load test results https://blog.process-one.net/ejabberd-massive-scalability-1node-2-million-concurrent-users/
    * Scaling a messaging service up to 12M+ connections: https://mrotaru.wordpress.com/2013/10/10/scaling-to-12-million-concurrent-connections-how-migratorydata-did-it/
    * Explanation of kernel TCP settings https://www.frozentux.net/ipsysctl-tutorial/chunkyhtml/tcpvariables.html