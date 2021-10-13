At the current state, every process is able to communicate with any other process by default.

1. in *DS_simulation.py* edit the *n_processes* parameter of the function call *simpleTest* to set the number of processes/virtual machine to deploy.
2. in *DS_simulation.py* edit the logger flag to setup the logger behaviour (after the comment 'logger configuration').
3. in *process.py* edit after the comments 'SETTING UP PRIMITIVES' and 'PROTOCOL' to setup the primitives to deploy and the protocol to execute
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