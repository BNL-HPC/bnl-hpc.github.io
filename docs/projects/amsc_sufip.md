---
title: "American Science Cloud Scientific User Facility -Infrastructure Partnership"
summary: "Cross-facility data streaming workflow using ESnet/EJFAT targeting large detector datasets and low-latency, near-real-time delivery using UDP."
website_url: ""
github_url: ""
docs_url: ""
is_active: true
---
# Project Title

## Description
Nuclear physics experiments will increasingly rely on computing resources distributed across facilities to process and analyze detector data.  However, the software infrastructure to enable such data and analysis workflows is still lacking. This is a cross-facility streaming workflow developed as a nuclear physics demonstrator for the American Science Cloud Scientific User Facilities Infrastructure Partnership (AmSC SUF-IP). The workflow uses the ESnet--Jefferson Lab FPGA Accelerated Transport (EJFAT) service and its segmentation and reassembly library, E2SAR, to distribute event batches to parallel workers and return reduced results for monitoring. We evaluate transport performance using synthetic data transferred between Brookhaven National Laboratory and NERSC Perlmutter, and measure application performance using reconstructed GlueX events. The synthetic benchmarks show that event delivery depends on the receiver configuration and improves with a larger receiver buffer in the configurations tested. With GlueX data, the workflow reached a sender bandwidth of 40 Gbit/s from a single node at BNL and a reported processing rate of approximately 80,000 event instances per second on a single compute node at NERSC Perlmutter.

## References
- [Project GitHub](https://github.com/atif4461/AmSC_SUF_IP)
- BNL Team
    - Meifeng Lin
    - Mohammad Atif
- Jefferson Lab Team
    - David Lawrence
    - Michael Nycz
    - Nathan Brei

## Artifacts

BNL to NERSC Perlmutter streaming transfer:

<video controls width="70%" src="../../assets/videos/bnl2nersc_trim.mp4"></video>

BNL to Jefferson Lab streaming transfer:

<video controls width="70%" src="../../assets/videos/bnl2jlab_trim.mp4"></video>


