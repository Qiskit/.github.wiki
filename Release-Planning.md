This is a living document detailing upcoming releases of qiskit. Dates and content are subject to change.

## [qiskit](https://github.com/Qiskit/qiskit) (metapackage) 
Key contact: [@mtreinish](https://github.com/mtreinish)  
https://qiskit.org/documentation/release_notes.html

 * Remove qiskit-ignis: deprecated in 0.33 (Dec 2021) it should be removed not before 3 months after then.

## [qiskit-terra](https://github.com/Qiskit/qiskit-terra/) 
Key contact: [@1ucian0](https://github.com/1ucian0)  
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-terra.svg)](https://github.com/Qiskit/qiskit-terra/releases)
 * Initial QASM3 i/o support (luciano) with control flow in circuits (kevin)
 * inserting simulator errors in circuits (itoko chris jake)
 * EvolutionGate (julien)
 * ISA definition (ali and matt)

### [0.20](https://github.com/Qiskit/qiskit-terra/milestone/19) 
**(approx. date: first-half of 2022)**
 * feature1

## [qiskit-aer](https://github.com/Qiskit/qiskit-aer) 
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-aer.svg)](https://github.com/Qiskit/qiskit-aer/releases)  
Key contact: [@chriseclectic](https://github.com/chriseclectic)  

 * [Cluster backend for circuits](https://github.com/Qiskit/qiskit-aer/pull/1281) with Dask

### 0.10
**(approx. ??)**
 * [Cluster backend for shots](https://github.com/Qiskit/qiskit-aer/pull/1298) with Dask

## [qiskit-optimization](https://github.com/Qiskit/qiskit-optimization)
Key contact: [@stefan-woerner](https://github.com/stefan-woerner)  
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-optimization.svg)](https://github.com/Qiskit/qiskit-optimization/releases)
 * [Gurobi Optimizer](https://github.com/Qiskit/qiskit-optimization/pull/45)
 * [Model translation framework](https://github.com/Qiskit/qiskit-optimization/pull/122)
 * [Indicator constraint](https://github.com/Qiskit/qiskit-optimization/pull/151)
 * [Code cleanup](https://github.com/Qiskit/qiskit-optimization/pull/114)
 * [Bug fixes](https://github.com/Qiskit/qiskit-optimization/pull/97)

### 0.3 (~Dec 15)
 * ??

## [qiskit-nature](https://github.com/Qiskit/qiskit-nature)
Key contact: [@stefan-woerner](https://github.com/stefan-woerner)  
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-nature.svg)](https://github.com/Qiskit/qiskit-nature/releases)
 * [Updated Drivers](https://github.com/Qiskit/qiskit-nature/issues/147)
 * [New QMolecule object](https://github.com/Qiskit/qiskit-nature/issues/148)
 * [Protein Folding](https://github.com/Qiskit/qiskit-nature/issues/150)

### 0.3 (~Dec 15)
 * [Lattice Model](https://github.com/Qiskit/qiskit-nature/pull/365)

## [qiskit-finance](https://github.com/Qiskit/qiskit-finance)
Key contact: [@stefan-woerner](https://github.com/stefan-woerner)  
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-finance.svg)](https://github.com/Qiskit/qiskit-finance/releases)
 * [Enhance PortfolioOptimization](https://github.com/Qiskit/qiskit-finance/pull/57)

### 0.3 (approx. date: ??)
 * ??

## [qiskit-machine-learning](https://github.com/Qiskit/qiskit-machine-learning)
Key contact: [@stefan-woerner](https://github.com/stefan-woerner)  
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-machine-learning.svg)](https://github.com/Qiskit/qiskit-machine-learning/releases)
 * [improvements in performance](https://github.com/qiskit/qiskit-machine-learning/issues/57)
 * [Migrate QGANs to new interfaces](https://github.com/qiskit/qiskit-machine-learning/issues/48)
 * Improve PyTorch integration

### 0.3 (~Dec 15)
 * ??

## [qiskit-ibmq-provider](https://github.com/Qiskit/qiskit-ibmq-provider/) 
Key contact: [@jyu00](https://github.com/jyu00)  

*To be moved and renamed (https://github.com/Qiskit-Partners/qiskit-ibm)*  

Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-ibmq-provider.svg)](https://github.com/Qiskit/qiskit-ibmq-provider/releases)

### 0.19 (after qiskit-ibm 0.1 released)
 * The deprecation-warning release

## [qiskit-ibm](https://github.com/Qiskit-Partners/qiskit-ibm) 
Key contact: [@rathishcholarajan](https://github.com/rathishcholarajan)  

### 0.1 (approx. date: ??)
 * Initial release

## [qiskit-experiments](https://github.com/Qiskit/qiskit-experiments)
Key contact: [@coruscating](https://github.com/coruscating)  
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-experiments.svg)](https://github.com/Qiskit/qiskit-experiments/releases)
 * First release: RB, tomography, QV, T1, T2*, spectroscopy, simple calibrations
 * Support for ResultsDB for every released experiment

### 0.2 (~Dec 15)
 * Refactored experiment classes
 * Saving and loading composite experiments working with ResultsDB and frontend
 * Discriminator and level 1 data handling
 * Simplified and improved calibrations workflow

## [qiskit-dynamics](https://github.com/qiskit/qiskit-dynamics) 
Key contact: [@DanPuzzuoli](https://github.com/DanPuzzuoli)  
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-dynamics.svg)](https://github.com/Qiskit/qiskit-dynamics/releases)  
 * Initial release
 * Build models in terms of arbitrary operators
 * Model transformations: rotating frames, rotating wave approximation
 * Signals with carrier frequencies
 * Solver interface
 * JAX integration: automatic differentiation, just-in-time compilation
 * User choice of numerical methods for evaluating models

### 0.2 (approx. date: Dec 8)
 * Add support for JAX sparse type - recommended only for use on CPU.
 * Add parallelized JAX fixed-step solvers - recommended only for use on GPU.
 * Refactor dispatch and Array class, separating Array from dispatch module, and 
   deprecating direct usage of the dispatch module in preparation for future changes.

## [qiskit-runtime](https://github.com/Qiskit-Partners/qiskit-runtime)
Key contact: [@jyu00](https://github.com/jyu00)  
Current release: n/a 

### 0.1
**(approx. date: ??)**
 * 

## [qiskit-ignis](https://github.com/Qiskit/qiskit-ignis)
Key contact: None  
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-experiments.svg)](https://github.com/Qiskit/qiskit-experiments/releases)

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
**Key contact:** [@zlatko-minev](https://github.com/zlatko-minev)  
**Current release:** [![Release](https://img.shields.io/github/release/Qiskit/qiskit-metal.svg)](https://github.com/Qiskit/qiskit-metal/releases)


### 0.0.5 (Dec)
 *  


# Deprecated packages

## [qiskit-aqua](https://github.com/Qiskit/qiskit-aqua) 
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-aqua.svg)](https://github.com/Qiskit/qiskit-aqua/releases)
  
Repo was archived on December 2021.  
The code included in qiskit-aqua was split out to separate application repositories, with core algorithm and operator function moving to qiskit-terra.