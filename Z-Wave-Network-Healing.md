The zWave binding supports features to attempt to heal the network if nodes become unresponsive. It must however be noted that the binding can't work miracles, and if you are constantly seeing dead nodes, then this is likely an issue with network topology. You should look at trying to rectify this by adding nodes to fill in blank areas etc.

The network heal, and dead node handling within the binding should however allow for a reasonable response to occasional network problems. This page describes what happens.

## Dead node handling
The binding checks for dead nodes every minute or so. If a dead node is detected, the binding will set the node to active again, and perform a heal on the dead node.

## Nightly network heal
A nightly heal will perform a complete network heal at a specified time. It is recommended that this is done when you're not expecting a lot of network activity since it can cause the network to slow down while the controller is updating neighbours and routes.
Network heal is configured by setting the _healtime_ configuration parameter to a time (in hours) when you want the heal to run.

The heal performs the following steps.
* Ping the node to see if it's awake
* Update all the neighbours so that all nodes know who is around them
* Update the associations so that we know which nodes need to talk to others
* Update the routes between devices that have associations set
* Retrieve the neighbour list so that the binding knows who's out there
* Ping the node to see if it's awake
* Save the device files

If a step fails or times out, it will be repeated 5 times. If after 5 attempts the step has not been successfully completed, the heal will fail for that node, and the system will move on to the next node.

It has been observed that the _update neighbours_ step can fail - especially when updating the controller. This is also seen on OZW. As above, the step will be retried, and most of the time this will fix the issue. I have however seen the _update neighbours_ fail continuously if there's a major configuration of the network.

For mains nodes the heal function simply runs each node in turn, however for battery nodes, the heal function waits until it receives a wakeup from the device and then attempts to continue the heal. Battery nodes in zWave are difficult to manage, and the heal is not always successful. However, this should not be a big issue since battery nodes do not participate in routing.

![Z-Wave Heal Status](habmin_zwave_heal_status.png)

It is also possible to perform a manual heal by pressing the _Heal_ button in HABmin. This will do exactly the same as the nightly heal does.

The above image shows the zWave node status - this has a line showing the heal status.

