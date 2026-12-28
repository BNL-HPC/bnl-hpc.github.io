---
title: "AmSC SUF IP: American Science Cloud Scientific User Facility Infrastructure Partnership"
summary: "A DOE multi-laboratory initiative linking experimental user facilities with high-performance computing (HPC) and AI services under a unified, federated cloud environment. As a nuclear physics demonstrator, BNL and Jefferson Lab develop a cross-facility, UDP-based data-streaming workflow using ESnet/EJFAT for low-latency, near-real-time delivery and processing of large detector datasets."
website_url: "https://amsc.energy.gov"
github_url: ""
docs_url: "https://docs.amsc.energy.gov"
is_active: true
---
# American Science Cloud Scientific User Facility Infrastructure Partnership (AmSC SUF IP)

## Description
The [American Science Cloud](https://amsc.energy.gov) (AmSC) Scientific User Facility Infrastructure Partnership (SUF IP) is a U.S. Department of Energy (DOE) multi-laboratory initiative designed to link the nation's premier experimental user facilities with high-performance computing (HPC) and AI services under a unified, federated cloud environment. In domains such as nuclear physics, experiments increasingly rely on computing resources distributed across facilities to process and analyze large detector datasets, yet the software infrastructure needed to orchestrate low-latency, cross-facility data and analysis workflows remains limited.

As a nuclear physics demonstrator for AmSC SUF IP, Brookhaven National Laboratory (BNL) and Thomas Jefferson National Accelerator Facility (Jefferson Lab) are developing a cross-facility, UDP-based streaming workflow for near-real-time detector data delivery and processing. The workflow uses the ESnet–Jefferson Lab FPGA Accelerated Transport (EJFAT) service and its segmentation and reassembly library, E2SAR, to distribute detector event batches over wide-area networks to parallel compute workers and return reduced results for live monitoring.

Transport and application performance have been evaluated across DOE experimental and computing facilities, including streaming transfers from BNL to NERSC Perlmutter and from BNL to Jefferson Lab. Synthetic transport benchmarks between BNL and NERSC Perlmutter show that event delivery depends on receiver configuration and improves with larger receiver buffers in the tested setups. In application benchmarks using reconstructed GlueX events, the workflow reached a sender bandwidth of 40 Gbit/s from a single node at BNL and a reported processing rate of approximately 80,000 event instances per second on a single compute node at NERSC Perlmutter.

## Team
- **Brookhaven National Laboratory** — Meifeng Lin, Mohammad Atif
- **Thomas Jefferson National Accelerator Facility (Jefferson Lab)** — David Lawrence, Michael Nycz, Nathan Brei

## References
- [American Science Cloud Website](https://amsc.energy.gov)
- [American Science Cloud Documentation](https://docs.amsc.energy.gov)
- [Official DOE Genesis Mission Platform Page](https://www.energy.gov/undersecretaryforscience/genesis-mission/genesis-mission-platform)
- [EJFAT GitHub](https://github.com/JeffersonLab/ejfat)
- [E2SAR GitHub](https://github.com/JeffersonLab/E2SAR)

## Demonstrations
**BNL to NERSC Perlmutter streaming transfer:**

<video controls width="70%" src="../../assets/videos/bnl2nersc_trim.mp4"></video>

**BNL to Jefferson Lab streaming transfer:**

<video controls width="70%" src="../../assets/videos/bnl2jlab_trim.mp4"></video>

## Artifacts
- [AmSC SUF IP Demonstrator](https://github.com/atif4461/AmSC_SUF_IP) - Cross-facility streaming workflow software, web-based monitoring interface, and EJFAT/E2SAR sender and receiver benchmark scripts.
