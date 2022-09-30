This is a living document detailing upcoming releases of Qiskit. Dates and content are subject to change.

## [qiskit](https://github.com/Qiskit/qiskit) (metapackage) 
Key contact: [@mtreinish](https://github.com/mtreinish)  
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit.svg)](https://qiskit.org/documentation/release_notes.html) 

Currently includes: 
 * [Qiskit Terra](#qiskit-terra) `qiskit-terra`	 
 * In process to be removed:
   * [Qiskit IBM Quantum Provider](#qiskit-ibmq-provider) `qiskit-ibmq-provider`
   * [Qiskit Aer](#qiskit-aer):
       * `qiskit-aer 0.11` start the deprecation timer for removing it as a release note and allows for `qiskit_aer` to be use instead of `qiskit.providers.aer`.
       * In `qiskit-terra 0.22` the namespace `qiskit.provider.aer` and `qiskit.Aer` will deprecate warning.
       * 6 months later after `qiskit-aer 0.11` (Sep 15, 2022), the package will be removed from the meta-package (not before April, 2023). 

## [qiskit-terra](https://github.com/Qiskit/qiskit-terra/) 
Key contact: [@1ucian0](https://github.com/1ucian0)  
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-terra.svg)](https://github.com/Qiskit/qiskit-terra/releases)

Terra has a fixed 3-month Jan-April-July-Oct cycle.

**[0.22](https://github.com/Qiskit/qiskit-terra/milestone/26) (early Oct 2022)**
 * Important Dates:
   - Feature, Deprecation, and Removal Proposal Deadline: September 15th, 2022
   - Target RC1 date: September 29th, 2022
   - Aimed released: October 11th, 2022
 * `qiskit.provider.aer` and `qiskit.Aer` will be deprecated
 * Custom backend transpiler stages: https://github.com/Qiskit/qiskit-terra/pull/8648
 * Transpiler Plugins: https://github.com/Qiskit/qiskit-terra/pull/8305
 * Sabre things: https://github.com/Qiskit/qiskit-terra/pull/8552, https://github.com/Qiskit/qiskit-terra/pull/8572, https://github.com/Qiskit/qiskit-terra/pull/8388, and https://github.com/Qiskit/qiskit-terra/pull/7977
 * Algorithms to primitives
 * Transpiler support for control flow: https://github.com/Qiskit/qiskit-terra/issues/8630


## [qiskit-aer](https://github.com/Qiskit/qiskit-aer) 
Key contact: [@chriseclectic](https://github.com/chriseclectic)  
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-aer.svg)](https://github.com/Qiskit/qiskit-aer/releases)  

 * It is now recommended to import from the package `qiskit_aer` rather than `qiskit.providers.aer`, though those imports will continue to work for several more Terra versions, and will begin warning shortly.  This is one of the last pieces of work towards completely disentangling the old namespace packaging. https://github.com/Qiskit/qiskit-aer/pull/1526 See https://github.com/qiskit-community/feedback/wiki/Release-Planning#qiskit-metapackage for more information.
 * A new subclass of `qiskit.quantum_info.Statevector` that uses Aer’s simulators to evolve.
 * Aer's implementation of `Sampler` and `Estimator` (subject to any changes to the interface Terra 0.22 makes)
 * Support for running with Nvidia’s cuQuantum.

**[0.12](https://github.com/Qiskit/qiskit-aer/milestone/21) (approx. date: ??)**
 * ??

## [qiskit-optimization](https://github.com/Qiskit/qiskit-optimization)
Key contact: [@t-imamichi](https://github.com/t-imamichi)  
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-optimization.svg)](https://github.com/Qiskit/qiskit-optimization/releases)

**0.5 (approx. date: ?)**

 * ?

## [qiskit-nature](https://github.com/Qiskit/qiskit-nature)
Key contact: [@pbark](https://github.com/pbark) and [@mrossinek](https://github.com/mrossinek)  
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-nature.svg)](https://github.com/Qiskit/qiskit-nature/releases)
   - Lattice problem
   - HDF5 integration
   - MP2 coefficients
   - PH hamiltonian
   - OOVQE
   - Seniority zero
   - Protein folding result interpretation
   - Logarithmic mapper
   - Finalize driver updates

**[0.5](https://github.com/Qiskit/qiskit-nature/milestone/3) (approx. date: Nov 2022)**

 * ??

## [qiskit-finance](https://github.com/Qiskit/qiskit-finance)
Key contact: [@stefan-woerner](https://github.com/stefan-woerner)  
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-finance.svg)](https://github.com/Qiskit/qiskit-finance/releases)
 * [Enhance PortfolioOptimization](https://github.com/Qiskit/qiskit-finance/pull/57)

**0.4 (approx. date: ??)**
 * ??

## [qiskit-machine-learning](https://github.com/Qiskit/qiskit-machine-learning)
Key contact: [@adekusar-drl](https://github.com/adekusar-drl)  
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-machine-learning.svg)](https://github.com/Qiskit/qiskit-machine-learning/releases)

**0.5 (approx. date: after `terra 0.22`)**
 - Implement a new `QuantumKernel` based on the Fidelity primitive: https://github.com/Qiskit/qiskit-machine-learning/issues/456
 - Implement a new `EstimatorQNN` based on the Estimator primitive: https://github.com/Qiskit/qiskit-machine-learning/issues/401
 - Implement a new `SamplerQNN` based on the Sampler primitive: https://github.com/Qiskit/qiskit-machine-learning/issues/400
 - Add a new Quantum Convolutional Neural Network tutorial. Already available here: https://qiskit.org/documentation/machine-learning/tutorials/11_quantum_convolutional_neural_networks.html
 - Deprecate the runtime client: https://github.com/Qiskit/qiskit-machine-learning/issues/472

## [qiskit-ibmq-provider](https://github.com/Qiskit/qiskit-ibmq-provider/) 
Key contact: [@rathishcholarajan](https://github.com/rathishcholarajan)  

Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-ibmq-provider.svg)](https://github.com/Qiskit/qiskit-ibmq-provider/releases)

0.19 is the last release of qiskit-ibmq-provider with new features. It will be split into 3 separate providers:
  * qiskit-ibm-provider
  * qiskit-ibm-experiment
  * qiskit-ibm-runtime 

**0.20 (approx. date: end of Sep)**
 * deprecation warning and migration guide

## [qiskit-ibm-provider](https://github.com/Qiskit/qiskit-ibm-provider) 
Key contact: TBD  

Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-ibm-provider.svg)](https://github.com/Qiskit/qiskit-ibm-provider/releases)

**0.1 (approx. date: end of Sep)**
 * Initial release

## [qiskit-ibm-experiment](https://github.com/Qiskit/qiskit-ibm-experiment) 
Key contact: [@gadial](https://github.com/gadial)  

Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-ibm-experiment.svg)](https://github.com/Qiskit/qiskit-ibm-experiment/releases)

**0.2 (approx. date: ?)**
 * ??

## [qiskit-ibm-runtime](https://github.com/Qiskit/qiskit-ibm-runtime) 
Key contact(s): [@rathishcholarajan](https://github.com/rathishcholarajan), [@daka1510](https://github.com/daka1510)

Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-ibm-runtime.svg)](https://github.com/Qiskit/qiskit-ibm-runtime/releases)

**0.7 (approx. date: ??)**
 * ??

## [qiskit-experiments](https://github.com/Qiskit/qiskit-experiments)
Key contact: [@coruscating](https://github.com/coruscating)  
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-experiments.svg)](https://github.com/Qiskit/qiskit-experiments/releases)

**0.5 (approx. date: November)**
 * Improved RB performance
 * Improved backend V2 compatibility
 * Two qubit experiments
 * Tomography updates
 * Refactored documentation

## [qiskit-dynamics](https://github.com/qiskit/qiskit-dynamics) 
Key contact: [@DanPuzzuoli](https://github.com/DanPuzzuoli)  
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-dynamics.svg)](https://github.com/Qiskit/qiskit-dynamics/releases)  

**0.4 (approx. date: TBD)**
 * ?


## [qiskit-metal](https://github.com/Qiskit/qiskit-metal)
**Key contact:** [@zlatko-minev](https://github.com/zlatko-minev)  
**Current release:** [![Release](https://img.shields.io/github/release/Qiskit/qiskit-metal.svg)](https://github.com/Qiskit/qiskit-metal/releases)


**0.2.0 (approx. date: )**
 *  ??

***

# Deprecated packages

These repositories are archived and no longer maintained.

## [qiskit-ignis](https://github.com/Qiskit/qiskit-ignis)
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-ignis.svg)](https://github.com/Qiskit/qiskit-ignis/releases)

Repository was archived on July 2022.  

Replaced by `qiskit-experiments`. Checkout [the migration guide](https://github.com/Qiskit/qiskit-ignis#migration-guide).


## [qiskit-runtime](https://github.com/Qiskit-Partners/qiskit-runtime)
Current release: never released.

Repository was archived on February 2021.  
This repository has been merged with `qiskit-ibm-runtime` to keep documentation closer to code. This repository is archived and no longer maintained.

## [qiskit-aqua](https://github.com/Qiskit/qiskit-aqua) 
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-aqua.svg)](https://github.com/Qiskit/qiskit-aqua/releases)
  
Repository was archived on December 2021.  
The code included in qiskit-aqua was split out to separate application repositories (`qiskit-optimization`, `qiskit-machine-learning`, `qiskit-nature`, `qiskit-finance`), with core algorithm and operator function moved to `qiskit-terra`.
