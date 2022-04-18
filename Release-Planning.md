This is a living document detailing upcoming releases of Qiskit. Dates and content are subject to change.

## [qiskit](https://github.com/Qiskit/qiskit) (metapackage) 
Key contact: [@mtreinish](https://github.com/mtreinish)  
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit.svg)](https://qiskit.org/documentation/release_notes.html) 

For future release:
 * Remove qiskit-ignis: deprecated in 0.33 (Dec 2021) it should be removed not before 3 months after then.

## [qiskit-terra](https://github.com/Qiskit/qiskit-terra/) 
Key contact: [@1ucian0](https://github.com/1ucian0)  
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-terra.svg)](https://github.com/Qiskit/qiskit-terra/releases)
 * The introduction of multithreaded modules written in Rust to accelerate the performance of certain portions of Qiskit Terra and improve scaling with larger numbers of qubits. 
 * More native support for working with a `Target` in the transpiler. 
 * The introduction of the `qiskit.primitives` module. 

**[0.21](https://github.com/Qiskit/qiskit-terra/milestone/23) (approx. date: June 30 2022)**
 Important Dates:
 * Feature, Deprecation, and Removal Proposal Deadline: June 2, 2022
 * Target RC1 date: June 23, 2022

## [qiskit-aer](https://github.com/Qiskit/qiskit-aer) 
Key contact: [@chriseclectic](https://github.com/chriseclectic)  
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-aer.svg)](https://github.com/Qiskit/qiskit-aer/releases)  

 * [Cluster backend for shots](https://github.com/Qiskit/qiskit-aer/pull/1298) with Dask

**[0.11](https://github.com/Qiskit/qiskit-aer/milestone/18) (approx. date: ??)**
 * ??

## [qiskit-optimization](https://github.com/Qiskit/qiskit-optimization)
Key contact: [@t-imamichi](https://github.com/t-imamichi)  
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-optimization.svg)](https://github.com/Qiskit/qiskit-optimization/releases)
 * [Gurobi Optimizer](https://github.com/Qiskit/qiskit-optimization/pull/45)
 * [Model translation framework](https://github.com/Qiskit/qiskit-optimization/pull/122)
 * [Indicator constraint](https://github.com/Qiskit/qiskit-optimization/pull/151)
 * [Code cleanup](https://github.com/Qiskit/qiskit-optimization/pull/114)
 * [Bug fixes](https://github.com/Qiskit/qiskit-optimization/pull/97)

**0.4 (approx. date: Apr 2022, after Terra 0.20 release)**
 - [Text representation](https://github.com/Qiskit/qiskit-optimization/issues/77)

## [qiskit-nature](https://github.com/Qiskit/qiskit-nature)
Key contact: [@pbark](https://github.com/pbark) and [@mrossinek](https://github.com/mrossinek)  
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-nature.svg)](https://github.com/Qiskit/qiskit-nature/releases)
 * [Updated Drivers](https://github.com/Qiskit/qiskit-nature/issues/147)
 * [New QMolecule object](https://github.com/Qiskit/qiskit-nature/issues/148)
 * [Protein Folding](https://github.com/Qiskit/qiskit-nature/issues/150)

**[0.4](https://github.com/Qiskit/qiskit-nature/milestone/2) (approx. date: Apr 2022, after Terra 0.20 release)**
 - Lattice problem
 - Backlog
   - HDF5 integration
   - MP2 coefficients
   - PH hamiltonian
   - OOVQE
   - Seniority zero
   - Protein folding result interpretation
   - Logarithmic mapper
   - Finalize driver updates

## [qiskit-finance](https://github.com/Qiskit/qiskit-finance)
Key contact: [@stefan-woerner](https://github.com/stefan-woerner)  
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-finance.svg)](https://github.com/Qiskit/qiskit-finance/releases)
 * [Enhance PortfolioOptimization](https://github.com/Qiskit/qiskit-finance/pull/57)

**0.4 (approx. date: ??)**
 * ??

## [qiskit-machine-learning](https://github.com/Qiskit/qiskit-machine-learning)
Key contact: [@adekusar-drl](https://github.com/adekusar-drl)  
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-machine-learning.svg)](https://github.com/Qiskit/qiskit-machine-learning/releases)
 - A new `TorchRuntime` for on cloud based model training
 - Added support for free/user parameters to `QuantumKernel`, thus a feature map can be trained before a model is fit.
 - A new `PegasosQSVC` classifier that in some cases may outperform a regular `QSVC`.

**0.4 (approx. date: Apr 2022, after Terra 0.20 release)**
 - Quantum Boltzmann Machine implementation
 - ExpectionValueQNN (depends on new Terra primitives)
 - Performance improvements

## [qiskit-ibmq-provider](https://github.com/Qiskit/qiskit-ibmq-provider/) 
Key contact: [@rathishcholarajan](https://github.com/rathishcholarajan)  

Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-ibmq-provider.svg)](https://github.com/Qiskit/qiskit-ibmq-provider/releases)

0.19 is the last release of qiskit-ibmq-provider. It will be split into 3 separate providers:
  * qiskit-ibm-provider
  * qiskit-ibm-experiment
  * qiskit-ibm-runtime 

## [qiskit-ibm-provider](https://github.com/Qiskit/qiskit-ibm-provider) 
Key contact: [@rathishcholarajan](https://github.com/rathishcholarajan)  

Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-ibm-provider.svg)](https://github.com/Qiskit/qiskit-ibm-provider/releases)

**0.1 (approx. date: towards end of March 2022)**
 * Initial release

## [qiskit-ibm-experiment](https://github.com/Qiskit/qiskit-ibm-experiment) 
Key contact: [@gadial](https://github.com/gadial)  

Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-ibm-experiment.svg)](https://github.com/Qiskit/qiskit-ibm-experiment/releases)

**0.1 (approx. date: towards end of March 2022)**
 * Initial release

## [qiskit-ibm-runtime](https://github.com/Qiskit/qiskit-ibm-runtime) 
Key contact(s): [@rathishcholarajan](https://github.com/rathishcholarajan), [@daka1510](https://github.com/daka1510)

Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-ibm-runtime.svg)](https://github.com/Qiskit/qiskit-ibm-runtime/releases)

**0.5 (approx. date: ??)**
 * ??

## [qiskit-experiments](https://github.com/Qiskit/qiskit-experiments)
Key contact: [@coruscating](https://github.com/coruscating)  
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-experiments.svg)](https://github.com/Qiskit/qiskit-experiments/releases)
 * Refactored experiment classes
 * Saving and loading composite experiments working with ResultsDB and frontend
 * Simplified and improved calibrations workflow

**[0.3](https://github.com/Qiskit/qiskit-experiments/milestone/3) (approx. date: April)**
 * Additional experiments to support monitoring and calibrations workflow
 * Improved handling of analysis callbacks and experiment metadata
 * Restless experiments

## [qiskit-dynamics](https://github.com/qiskit/qiskit-dynamics) 
Key contact: [@DanPuzzuoli](https://github.com/DanPuzzuoli)  
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-dynamics.svg)](https://github.com/Qiskit/qiskit-dynamics/releases)  
 * Add support for JAX sparse type - recommended only for use on CPU.
 * Add parallelized JAX fixed-step solvers - recommended only for use on GPU.
 * Refactor dispatch and Array class, separating Array from dispatch module, and 
   deprecating direct usage of the dispatch module in preparation for future changes.

**0.3 (approx. date: ??)**
 * ??

## [qiskit-ignis](https://github.com/Qiskit/qiskit-ignis)

**_maintenance and compatibility fixes only_ state until retirement (not before April 2022). It is being replaced by qiskit-experiments**

Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-ignis.svg)](https://github.com/Qiskit/qiskit-ignis/releases)
 * small additions in topological codes
 * Deprecates the methods and functions that are going to live in qiskit-experiments
 * Once release, it will be in _maintenance and compatibility fixes only_ state until retirement. 
 * Migration guide: https://github.com/Qiskit/qiskit-ignis#migration-guide


## [qiskit-metal](https://github.com/Qiskit/qiskit-metal)
**Key contact:** [@zlatko-minev](https://github.com/zlatko-minev)  
**Current release:** [![Release](https://img.shields.io/github/release/Qiskit/qiskit-metal.svg)](https://github.com/Qiskit/qiskit-metal/releases)


**0.0.5 (approx. date: )**
 *  ??

***

# Deprecated packages

## [qiskit-aqua](https://github.com/Qiskit/qiskit-aqua) 
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-aqua.svg)](https://github.com/Qiskit/qiskit-aqua/releases)
  
Repository was archived on December 2021.  
The code included in qiskit-aqua was split out to separate application repositories (`qiskit-optimization`, `qiskit-machine-learning`, `qiskit-nature`, `qiskit-finance`), with core algorithm and operator function moved to `qiskit-terra`.

## [qiskit-runtime](https://github.com/Qiskit-Partners/qiskit-runtime)
Current release: never released.

Repository was archived on February 2021.  
This repository has been merged with `qiskit-ibm-runtime` to keep documentation closer to code. This repository is archived and no longer maintained.
