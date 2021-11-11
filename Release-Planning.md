This is a living document detailing upcoming releases of qiskit. Dates and content are subject to change.

## [qiskit](https://github.com/Qiskit/qiskit) (metapackage) 
Key contact: [@mtreinish](https://github.com/mtreinish)  
https://qiskit.org/documentation/release_notes.html

 * Remove qiskit-aqua (at the end of deprecation cycle, after final release at the end of June)
 * Remove qiskit-ignis (once deprecated, 3 months after the deprecation release)

### With the next qiskit-terra release
  * qiskit-aqua: to be removed
  * qiskit-ignis: to be marked as deprecated. It is replaced by qiskit-experiments.

## [qiskit-terra](https://github.com/Qiskit/qiskit-terra/) 
Key contact: [@1ucian0](https://github.com/1ucian0)  
Current release: [0.18](https://github.com/Qiskit/qiskit-terra/milestone/17) 
 * [Enable QV64/128 experiments](https://github.com/qiskit/qiskit-terra/issues/6436):
   * [dynamical decoupling](https://github.com/qiskit/qiskit-terra/issues/6438)
   * [cplex-based mapper](https://github.com/qiskit/qiskit-terra/issues/6437)
   * [pulse-optimized SU4](https://github.com/qiskit/qiskit-terra/issues/6439)
 * ID-as-Delay is going to be deprecated

### [0.19](https://github.com/Qiskit/qiskit-terra/milestone/18) 
**(approx. date: mid-November)**
 * Initial QASM3 i/o support (luciano) with control flow in circuits (kevin)
 * inserting simulator errors in circuits (itoko chris jake)
 * EvolutionGate (julien)
 * ISA definition (ali and matt)

## [qiskit-aer](https://github.com/Qiskit/qiskit-aer) 
Current release: 0.9  
Key contact: [@chriseclectic](https://github.com/chriseclectic)  

 * [Cluster backend for circuits](https://github.com/Qiskit/qiskit-aer/pull/1281) with Dask

### 0.10
**(approx. ??)**
 * [Cluster backend for shots](https://github.com/Qiskit/qiskit-aer/pull/1298) with Dask

## [qiskit-optimization](https://github.com/Qiskit/qiskit-optimization)
Key contact: [@stefan-woerner](https://github.com/stefan-woerner)  
Current release: [0.2](https://app.zenhub.com/workspaces/qiskit-applications-60755aa7f71df80010ea5629/board?releases=Z2lkOi8vcmFwdG9yL1JlbGVhc2UvNTk4NzA&repos=329700534)
 * [Gurobi Optimizer](https://github.com/Qiskit/qiskit-optimization/pull/45)
 * [Model translation framework](https://github.com/Qiskit/qiskit-optimization/pull/122)
 * [Indicator constraint](https://github.com/Qiskit/qiskit-optimization/pull/151)
 * [Code cleanup](https://github.com/Qiskit/qiskit-optimization/pull/114)
 * [Bug fixes](https://github.com/Qiskit/qiskit-optimization/pull/97)

### 0.3 (November - coordinated with Terra 0.19 release)
 * ??

## [qiskit-nature](https://github.com/Qiskit/qiskit-nature)
Key contact: [@stefan-woerner](https://github.com/stefan-woerner)  
Current release: [0.2](https://app.zenhub.com/workspaces/qiskit-applications-60755aa7f71df80010ea5629/board?releases=60761983e04f602731f47292&repos=137125898,331032371,342885422,333498711,329700534)
 * [Updated Drivers](https://github.com/Qiskit/qiskit-nature/issues/147)
 * [New QMolecule object](https://github.com/Qiskit/qiskit-nature/issues/148)
 * [Protein Folding](https://github.com/Qiskit/qiskit-nature/issues/150)

### 0.3 (November - coordinated with Terra 0.19 release)
 * [Lattice Model](https://github.com/Qiskit/qiskit-nature/pull/365)

## [qiskit-finance](https://github.com/Qiskit/qiskit-finance)
Key contact: [@stefan-woerner](https://github.com/stefan-woerner)  
Current release: 0.2
 * [Enhance PortfolioOptimization](https://github.com/Qiskit/qiskit-finance/pull/57)

### 0.3 (approx. date: ??)
 * ??

## [qiskit-machine-learning](https://github.com/Qiskit/qiskit-machine-learning)
Key contact: [@stefan-woerner](https://github.com/stefan-woerner)  
Current release: [0.2](https://app.zenhub.com/workspaces/qiskit-applications-60755aa7f71df80010ea5629/board?releases=607fee8bbee65b9366b361ed&repos=333498711)
 * [improvements in performance](https://github.com/qiskit/qiskit-machine-learning/issues/57)
 * [Migrate QGANs to new interfaces](https://github.com/qiskit/qiskit-machine-learning/issues/48)
 * Improve PyTorch integration

### 0.3 (November - coordinated with Terra 0.19 release)
 * ??

## [qiskit-ibmq-provider](https://github.com/Qiskit/qiskit-ibmq-provider/) 
Key contact: [@jyu00](https://github.com/jyu00)  

*To be moved and renamed (https://github.com/Qiskit-Partners/qiskit-ibm)*  

Current release: 0.17

### 0.18 (after qiskit-ibm 0.1 released)
 * The deprecation-warning release

## [qiskit-ibm](https://github.com/Qiskit-Partners/qiskit-ibm) 
Key contact: [@rathishcholarajan](https://github.com/rathishcholarajan)  

### 0.1 (approx. date: late October)
 * Initial release

## [qiskit-experiments](https://github.com/Qiskit/qiskit-experiments)
Key contact: [@coruscating](https://github.com/coruscating)  
Current release: 0.1
 * First release: RB, tomography, QV, T1, T2*, spectroscopy, simple calibrations
 * Support for ResultsDB for every released experiment

### 0.2 (November - coordinated with Terra 0.19 release)
 * Refactored experiment classes
 * Saving and loading composite experiments working with ResultsDB and frontend
 * Discriminator and level 1 data handling
 * Simplified and improved calibrations workflow

## [qiskit-dynamics](https://github.com/qiskit/qiskit-dynamics) 
Key contact: [@DanPuzzuoli](https://github.com/DanPuzzuoli)  

### 0.1 (approx. date: mid-Oct)
 * Initial release
 * Build models in terms of arbitrary operators
 * Model transformations: rotating frames, rotating wave approximation
 * Signals with carrier frequencies
 * Solver interface
 * JAX integration: automatic differentiation, just-in-time compilation
 * User choice of numerical methods for evaluating models

## [qiskit-runtime](https://github.com/Qiskit-Partners/qiskit-runtime)
Key contact: [@jyu00](https://github.com/jyu00)  
Current release: n/a 

### 0.1
**(approx. date: ??)**
 * 

## [qiskit-ignis](https://github.com/Qiskit/qiskit-ignis)
Key contact: None  
Current release: 0.6  
*Mostly frozen. All new development should live in qiskit-experiments*

Blockers to deprecate qiskit-ignis:
 * https://github.com/Qiskit/qiskit-ignis/pull/602 deprecates Ignis
 * https://github.com/Qiskit/qiskit-experiments/issues/110 Migration guide
 * qiskit-terra 0.19 release that includes https://github.com/Qiskit/qiskit-terra/pull/6867

### 0.7
**(approx. date: late June, coordinated with qiskit-experiments)**
 * small additions in topological codes
 * Deprecates the methods and functions that are going to live in qiskit-experiments
 * Once release, it will be in _maintenance and compatibility fixes only_ state until retirement. 
 
***


## [qiskit-metal](https://github.com/Qiskit/qiskit-metal)
[![License](https://img.shields.io/github/license/Qiskit/qiskit-metal.svg?style=popout-square)](https://opensource.org/licenses/Apache-2.0)<!--- long-description-skip-begin -->[![Release](https://img.shields.io/github/release/Qiskit/qiskit-metal.svg?style=popout-square)](https://github.com/Qiskit/qiskit-metal/releases)<!--- long-description-skip-begin -->[![join slack](https://img.shields.io/badge/slack-@qiskit-yellow.svg?logo=slack&style=popout-square)](https://ibm.co/joinqiskitslack)[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.4618153.svg)](https://doi.org/10.5281/zenodo.4618153)

**Key contact:** [@zlatko-minev](https://github.com/zlatko-minev)  
**Current release:** [0.0.4](https://github.com/Qiskit/qiskit-metal)
**Release plan:** Dec to 0.0.5 
> Qiskit Metal is an open-source framework for engineers and scientists to design superconducting quantum devices with ease.

<img src="https://raw.githubusercontent.com/Qiskit/qiskit-metal/main/docs/images/zkm_banner.png" alt="Qiskit Metal" width="250px">


# Deprecated packages

## [qiskit-aqua](https://github.com/Qiskit/qiskit-aqua) 
Current release: 0.9
  
Repo to be archived around September.  
The code included in qiskit-aqua was split out to separate application repositories, with core algorithm and operator function moving to qiskit-terra.