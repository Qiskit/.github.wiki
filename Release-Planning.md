This is a living document detailing upcoming releases in the Qiskit ecosystem. Dates and content are subject to change.

## [qiskit](https://github.com/Qiskit/qiskit) (metapackage) 
Key contact: [@mtreinish](https://github.com/mtreinish)  
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit.svg)](https://qiskit.org/documentation/release_notes.html) 

Currently includes: 
 * [Qiskit Terra](#qiskit-terra) `qiskit-terra`	 


**~0.44 (Jul 2023)~**
   * Removing from the metapackage:
     * [Qiskit IBM Quantum Provider](#qiskit-ibmq-provider) `qiskit-ibmq-provider`
     * [Qiskit Aer](#qiskit-aer) `qiskit-aer`
   * Deprecation of the following extras (including from `all`): `nature`, `machine-learning`, `finance`, and `optimization`.
   * https://github.com/Qiskit/qiskit-metapackage/ merged into https://github.com/Qiskit/qiskit-terra/ (which is renamed as https://github.com/Qiskit/qiskit/) (see https://github.com/Qiskit/RFCs/issues/41)

**0.45 (Oct 2023)**
   * Removing of the following extras (including from `all`): `nature`, `machine-learning`, `finance`, and `optimization`.
   * The metapackage will be removed as a concept. `qiskit-terra` will be the only `qiskit` dependency. 
   * metapackage released from https://github.com/Qiskit/qiskit-terra/



## [qiskit-terra](https://github.com/Qiskit/qiskit-terra/) 
Key contact: [@1ucian0](https://github.com/1ucian0)  
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-terra.svg)](https://github.com/Qiskit/qiskit-terra/releases)

Terra has a fixed 3-month Jan-April-July-Oct cycle.

**[0.45](https://github.com/Qiskit/qiskit-terra/milestone/31) (Oct 2023)**
 * The previous version was 0.25. The jump is because it needs to be in sync with the metapackage.
 * Important Dates:
   - Feature, Deprecation, and Removal Proposal Deadline: October 5, 2023
   - Target RC1 date: October 19, 2023
   - Target release date: October 26, 2023

## [qiskit-aer](https://github.com/Qiskit/qiskit-aer) 
Key contact: [@chriseclectic](https://github.com/chriseclectic)  
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-aer.svg)](https://github.com/Qiskit/qiskit-aer/releases)  

It is now recommended to import from the package `qiskit_aer` rather than `qiskit.providers.aer`, though those imports will continue to work for several more Terra versions, and will begin warning shortly.  This is one of the last pieces of work towards completely disentangling the old namespace packaging. https://github.com/Qiskit/qiskit-aer/pull/1526 See https://github.com/qiskit-community/feedback/wiki/Release-Planning#qiskit-metapackage for more information.

**0.13 (approx. date: end-Aug 2023)**
 * Milestone: https://github.com/Qiskit/qiskit-aer/milestone/24

## [qiskit-ibm-provider](https://github.com/Qiskit/qiskit-ibm-provider) 
Key contact(s): [@kt474](https://github.com/kt474)  
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-ibm-provider.svg)](https://github.com/Qiskit/qiskit-ibm-provider/releases)

**0.7 (approx. date: TBD)**  
 * Milestone: TBD

## [qiskit-ibm-experiment](https://github.com/Qiskit/qiskit-ibm-experiment) 
Key contact: [@gadial](https://github.com/gadial)   
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-ibm-experiment.svg)](https://github.com/Qiskit/qiskit-ibm-experiment/releases)

**0.2 (approx. date: TBD)**

## [qiskit-ibm-runtime](https://github.com/Qiskit/qiskit-ibm-runtime) 
Key contact(s): [@kt474](https://github.com/kt474)  
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-ibm-runtime.svg)](https://github.com/Qiskit/qiskit-ibm-runtime/releases)

**0.12 (approx. date: TBD)**

## [qiskit_sphinx_theme](https://github.com/Qiskit/qiskit_sphinx_theme/)
**Key contact:** [@Eric-Arellano](https://github.com/Eric-Arellano)  
**Current release:** [![Release](https://img.shields.io/github/release/Qiskit/qiskit_sphinx_theme.svg)](https://github.com/Qiskit/qiskit_sphinx_theme/releases)

**1.13 (approx. date: TBD)**

***

# Extensions

## [qiskit-experiments](https://github.com/Qiskit/qiskit-experiments)
Key contact: [@coruscating](https://github.com/coruscating)  
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-experiments.svg)](https://github.com/Qiskit/qiskit-experiments/releases)

**[0.6](https://github.com/Qiskit/qiskit-experiments/milestone/6) (approx. date: TBD)**
* First stage of analysis results refactoring
* Refactoring experiment class to allow custom passes


## [qiskit-dynamics](https://github.com/Qiskit-Extensions/qiskit-dynamics) 
Key contact: [@DanPuzzuoli](https://github.com/DanPuzzuoli)  
Current release: [![Release](https://img.shields.io/github/release/Qiskit-Extensions/qiskit-dynamics.svg)](https://github.com/Qiskit-Extensions/qiskit-dynamics/releases)  

***

# Community

## [qiskit-algorithms](https://github.com/Qiskit-community/qiskit-algorithms)
Key contact: [@ElePT](https://github.com/ElePT)  
Current release: [![Release](https://img.shields.io/github/release/Qiskit-community/qiskit-algorithms.svg)](https://github.com/Qiskit-community/qiskit-algorithms/releases)

## [qiskit-optimization](https://github.com/Qiskit/qiskit-optimization)
Key contact: [@t-imamichi](https://github.com/t-imamichi)  
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-optimization.svg)](https://github.com/Qiskit/qiskit-optimization/releases)

**0.6 (approx. date: TBD)**

 * Milestone: https://github.com/Qiskit/qiskit-optimization/milestone/2

## [qiskit-nature](https://github.com/Qiskit/qiskit-nature)
Key contact: [@mrossinek](https://github.com/mrossinek)  
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-nature.svg)](https://github.com/Qiskit/qiskit-nature/releases)

**0.7 (approx. date: mid April 2023)**

 * Milestone: https://github.com/Qiskit/qiskit-nature/milestone/5

## [qiskit-finance](https://github.com/Qiskit/qiskit-finance)
Key contact: [@stefan-woerner](https://github.com/stefan-woerner)  
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-finance.svg)](https://github.com/Qiskit/qiskit-finance/releases)

**0.4 (approx. date: TBD)**

## [qiskit-machine-learning](https://github.com/Qiskit/qiskit-machine-learning)
Key contact: [@adekusar-drl](https://github.com/adekusar-drl)  
Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-machine-learning.svg)](https://github.com/Qiskit/qiskit-machine-learning/releases)

**0.7 (approx. date: TBD)**
 * Milestone: https://github.com/Qiskit/qiskit-machine-learning/milestone/3


## [qiskit-metal](https://github.com/qiskit-community/qiskit-metal)
**Key contact:** [@zlatko-minev](https://github.com/zlatko-minev)  
**Current release:** [![Release](https://img.shields.io/github/v/release/qiskit-community/qiskit-metal.svg)](https://github.com/qiskit-community/qiskit-metal/releases)

**0.2 (approx. date: TBD)**

***

# Deprecated

These repositories are archived (or planned to) and no longer maintained.

## [qiskit-ibmq-provider](https://github.com/Qiskit/qiskit-ibmq-provider/) 

Current release: [![Release](https://img.shields.io/github/release/Qiskit/qiskit-ibmq-provider.svg)](https://github.com/Qiskit/qiskit-ibmq-provider/releases)

Repository will be archived on July 2023.  

Replaced by `qiskit-ibm-provider`, `qiskit-ibm-experiment`, and `qiskit-ibm-runtime` . Checkout [the migration guides](https://ibm.biz/provider_migration_guide).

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
