1. *DS_simulation.py*, end of file, comment/uncomment/edit to select one among *CompleteTopologySingleSwitch* and *CustomTopology* (additional dettails in [[Network Topology section|Network Topology]]).
- in case of *CompleteTopologySingleSwitch* edit the *n_processes* parameter to set the number of processes/virtual machines to deploy.
- in case of *CustomTopology* provides a [networkx's graph](https://networkx.org/documentation/stable/tutorial.html) to defined the network topology. Some topologies are available [here](https://networkx.org/documentation/stable/reference/generators.html).
2. *DS_simulation.py*, begin of file, edit the logger flag to setup the logger behaviour (after the comment 'logger configuration').
3. *process.py* edit after the comments 'SETTING UP PRIMITIVES' and 'PROTOCOL' to setup the primitives to deploy and the protocol to execute
4. Define new protocols/modules!

Run the following command to start the simulation
```
sudo python3 DS_simulation.py
```

The distributed protocol will run in background.

The mininet Command Line Interface will remain active to receive [mininet commands](http://mininet.org/walkthrough/#part-3-mininet-command-line-interface-cli-commands)

Type _exit_ to stop you simulation

Sometimes, expecially in case of errors/exceptions, the mininet environment may not properly shut down.

You can you the commmand

```
mn -c
```

to terminate the minet environment.