STACS proceeds in three main phases: initialization from disk, simulation of the neural network, and finalization to disk.
On disk, snapshots of the neural network enable persistence between simulation runs.
In addition to saving the network state at the end of a simulation run, periodic checkpointing of the network also occurs during simulation.