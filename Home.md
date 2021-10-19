# ANACIN-X Wiki

## Introduction

Non-deterministic results often arise unexpectedly in High Performance Computing (HPC) applications.  These make reproducible and correct results difficult to create.  As such, there is a need to improve the ability of software developers and scientists to comprehend root sources of non-determinism in their applications.  To this end, we present ANACIN-X.  This wiki is organized in the following order:

* The first section describes the components of the software.  
* The second section describes instructions for installation of the software.  **Please read this section carefully as there are a variety of different steps involved.**
* The third section lists the dependencies that the installation procedure will install on its own.  **We do not recommend installing all of the dependencies on your own.  Instead, use instructions in the installation section to install the dependencies, starting with those on installing Spack and Conda.**
* The fourth section describes how to run the software.  This is broken up into 3 main parts:
  1. How to run the software that produces kernel distance data.
  2. How to visualize data produced in the first part.
  3. Systems and settings that the project supports.
* At the end, we list the following 3 things:
  1. The project team
  2. Publications associated with the software
  3. Copyright and license information

## Software Overview

This repository contains a suite of tools for trace-based analysis of non-deterministic behavior in MPI applications. The core components of this tool suite are as follows.  More detail for each can be found in sections below: 
* **A Framework for Characterizing Root Sources of Non-Determinism as Graph Similarity**: To meet the challenges of non-determinism in HPC applications, we design a workflow for approximating the measure of non-determinism in a programs execution via graph kernel analysis.  This workflow is broken down into the following three stages that are described in more detail below this list:
  1. Execution Trace Collection
  2. Event Graph Construction
  3. Event Graph Kernel Analysis
* **Use Case Communication Patterns for Testing**: So that the user can test the framework mentioned above, we implement some representative sample MPI point-to-point, non-deterministic communication patterns for illustrating the value of the ANACIN-X workflow in the process of debugging non-determinism.  We provide the user with the option to choose one of three communication patterns for a given executation of ANACIN-X: 
  1. Message Race
  2. The Algebraic Multigrid 2013 (AMG 2013) pattern
  3. The Unstructured Mesh pattern
* **Kernel Distance Visualization**: After executing the framework mentioned above on one of the provided use cases, the user will have access to kernel distance data related to the execution made.  To help the user view the relationship between kernel distance and percent of non-determinism in a given communication pattern, we provide 2 ways to create a .png figure for data from a given set of runs. 
  1. Use a Jupyter notebook to generate and view the figure
  2. Use a command line tool to generate the figure.