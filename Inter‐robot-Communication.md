IP addresses are currently hard-coded:

| Hostname | Colour | IP address  |
|----------|--------|-------------|
| blinky   | red    | 192.168.1.2 |
| inky     | blue   | 192.168.1.3 |
| clyde    | yellow | 192.168.1.4 |

Communication is over WANET and uses the Python `socket` library.

The command for sending messages between robots would be:
<code>rostopic pub /send_message crues_comms/comms '{destination: blinky, topic: topic_name, data: hello}'</code>

Data can be a JSON object, and will be published on the specified topic by the receiver.