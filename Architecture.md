At a high level, AresDB stores most of its data in host memory (RAM that is connected to CPUs). The solution handles data ingestion using CPUs and recovery via disks. At query time, it transfers data from host memory to GPU memory for parallel processing on GPUs. As shown in Figure 2, below, AresDB consists of a memory store, a meta data store, and a disk store:

[[images/aresdb-architecture.png]]
