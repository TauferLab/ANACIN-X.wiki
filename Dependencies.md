
The following is a list of dependencies for ANACIN-X.  **Note** that if you follow the procedures on the [installation wiki page](https://github.com/TauferLab/ANACIN-X/wiki/Installation) for installation, you do not need to install the dependencies one at a time.  If your system supports it, we strongly recommend using the scripts provided to install the software, as described on the [installation wiki page](https://github.com/TauferLab/ANACIN-X/wiki/Installation).

### Installed by User
The following packages need to be installed by the user:
* spack
* conda
* C Compiler (e.g. GCC)
* Message passing interface such as MPI (e.g. openmpi, mpich)
  * If using automated installation, can also be installed via Spack.

### Installed by Spack
The following packages will be installed via spack:
* Message passing interface such as MPI (e.g. openmpi, mpich)
  * If using automated installation, can also be linked to user installed version of MPI.
* boost
* cmake
* igraph
* nlohmann-json
* libunwind (Optional for use with CSMPI submodule)
* spdlog

### Installed by Conda
The following packages will be installed via conda:
* ruptures
* pyelftools
* pkg-config
* pkgconfig
* eigen (first gets installed through Spack)

### Installed by Pip
The following packages will be installed via pip:
* grakel
* python-igraph
* mpi4py
* graphkernels
* ipyfilechooser (For use in Jupyter Notebook)

### Submodule Packages
The following packages will be installed as submodules to the installation of ANACIN-X:
* [PnMPI](https://github.com/LLNL/PnMPI/tree/f6fcc801ab9305352c510420c6439b7d48a248dc)
* [sst-dumpi](https://github.com/TauferLab/sst-dumpi/tree/b47bb77ccbe3b87d585e3701e1a5c2f8d3626176)
* [Pluto](https://github.com/TauferLab/Pluto/tree/main)
* [dumpi_to_graph](https://github.com/TauferLab/dumpi_to_graph/tree/3966d25a916ddf0cd5e4e71ce71702798c0f39e1)
* [CSMPI](https://github.com/TauferLab/CSMPI/tree/367a1c3bdba1511ad5d415daecf714ea01c536c6)

