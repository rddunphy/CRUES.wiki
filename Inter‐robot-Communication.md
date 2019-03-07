IP addresses are currently hard-coded:

| Hostname | Colour | IP address  |
|----------|--------|-------------|
| inky     | blue   | 192.168.1.2 |
| blinky   | red    | 192.168.1.3 |
| clyde    | yellow | 192.168.1.4 |

Communication is over WANET and will use the Python `socket` library.

The command for sending messages between robots would be:
<code>rostopic pub /send_message crues_comms/comms '{destination: blinky, data: hello}'</code>