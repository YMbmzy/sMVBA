# Dumbo2

about Dumbo2...

## Quick Start

Dumbo2 is written in Rust, but all benchmarking scripts are written in Python and run with [Fabric](http://www.fabfile.org/).
To deploy and benchmark a testbed of 4 nodes on your local machine, clone the repo and install the python dependencies:

```
$ git clone https://github.com/ac-dcz/Dumbo2
$ cd Dumbo2/benchmark
$ pip install -r requirements.txt
```

You also need to install Clang (required by rocksdb) and [tmux](https://linuxize.com/post/getting-started-with-tmux/#installing-tmux) (which runs all nodes and clients in the background). Finally, run a local benchmark using fabric:

```
$ fab local
```

This command may take a long time the first time you run it (compiling rust code in `release` mode may be slow) and you can customize a number of benchmark parameters in `fabfile.py`. When the benchmark terminates, it displays a summary of the execution similarly to the one below.

```
-----------------------------------------
 SUMMARY:
-----------------------------------------
 + CONFIG:
 Protocol: 0 
 DDOS attack: False 
 Committee size: 4 nodes
 Input rate: 10,000 tx/s
 Transaction size: 512 B
 Faults: 0 nodes
 Execution time: 32 s

 Consensus timeout delay: 2,000 ms
 Consensus sync retry delay: 10,000 ms
 Consensus max payloads size: 500 B
 Consensus min block delay: 0 ms
 Mempool queue capacity: 10,000 B
 Mempool max payloads size: 15,000 B
 Mempool min block delay: 0 ms

 + RESULTS:
 Consensus TPS: 10,036 tx/s
 Consensus BPS: 5,138,628 B/s
 Consensus latency: 142 ms

 End-to-end TPS: 9,985 tx/s
 End-to-end BPS: 5,112,331 B/s
 End-to-end latency: 188 ms
-----------------------------------------
```

## Alibaba Cloud Benchmarks

The cloud benchmark scripts are adapted from the Jcarus repository: see its
README for credentials, `fab create`, the collector (`fab collector-*`) and the
`fab install` / `fab remote` workflow. `benchmark/alibaba/` is identical in the
sMVBA, Tusk and GradedDAG repositories except `remote.py`; it differs from
Jcarus only where sharing its testbed requires it:

- `benchmark/settings.json` uses the same `instances.name` (`JcarusTestbed`),
  key and regions as Jcarus, so sMVBA is measured on the same machines. Do not
  run `fab create` again if the testbed already exists.
- `repo.name` (`sMVBA`) is both the checkout directory on the collector and the
  working directory on the nodes (`~/sMVBA`), so it does not overwrite the files
  of the other protocols. Run protocols one at a time.
- Protocol ports (`ports` in settings.json) must stay within 5000-9999. A
  testbed created by Jcarus only opens Jcarus' ports: run `fab install` from
  this directory once to add the 5000-9999 rule to its security groups.
- `fab collector-setup` deploys this repository at `~/sMVBA` on the shared
  collector, next to `~/Jcarus`, and installs the Go toolchain used by GradedDAG.
- Node and client parameters in `fabfile.py` follow the Jcarus configuration;
  `sync_timeout` plays the role of Jcarus' `node_sync_delay`, and the client
  waits that long (`--timeout`) once all nodes are reachable.
- Results use the same log parser and metrics as Jcarus and land in
  `benchmark/results/<timestamp>/`.
