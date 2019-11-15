# Welcome to the Caviness User Guide!

Users who are just getting started on any HPC system often have questions:

1. How do I connect to the system?
2. Where can I store data on the system?
3. How do I setup my shell environment?
4. How do I build or install software?

Not every HPC system answers these questions the same way.  The goal of this repository is to bundle together answers to the above questions and to provide tested examples that familiarize users with the concepts and procedures that underlie the answers to questions 3 and 4.

## About Caviness

Caviness is the third community cluster built by the University of Delaware in support of the research of a wide array of faculty and staff.  The cluster uses an OpenCompute (OCP) rack design for high component density.  The latest addition to the cluster contains in a single rack:

* 58 traditional compute nodes, each with 40 CPU cores and a minimum of 192 GiB of RAM
* 7 low-end GPU nodes, adding 1 x NVIDIA T4 GPU to the traditional node specs
* 2 general-purpose GPU nodes, adding 2 x NVIDIA V100 GPU to the traditional node specs
* 2 Lustre OSS servers, 2 Lustre OST (130 TB raw capacity each)
* 1 NFS server (120 TB raw capacity)
* 2 production-network ethernet switches
* 2 management-network ethernet switches
* 2 Intel OPA high-speed network switches

The rack is split into two zones, with the equipment in each zone powered by a shared large-scale AC/DC rectifier (nodes do not have power supplies in them) for more efficient power usage by the system.