# Installation of CFDEM

The original instructions can be found at the following [link](https://www.cfdem.com/media/CFDEM/docu/CFDEMcoupling_Manual.html).

[Home](Home)  
[Tutorial](tutorial)

## Prerequisites

The git software is highly recommended to download and update CFDEM.

To install git on Ubuntu

```text
sudo apt install git
```

The following packages are also needed (via the online manual).

NOTE: Some of these packages may have changed.

```bash
sudo apt install build-essential flex bison cmake zlib1g-dev libboost-system-dev libboost-thread-dev libopenmpi-dev openmpi-bin gnuplot libreadline-dev libncurses-dev libxt-dev libscotch-dev libptscotch-dev
```

## Cloning of repositories

To have CFDEM run, you will need both LIGGGHTS and OpenFOAM-5.x.

```bash
cd $HOME
mkdir -p Programs/CFDEM
cd Programs/CFDEM
git clone --recurse-submodules git@github.com:schrummy14/CFDEMcoupling-PUBLIC.git CFDEMcoupling-PUBLIC-5.x
cd ..
mkdir LIGGGHTS
cd LIGGGHTS
git clone https://github.com/schrummy14/LIGGGHTS_Flexible_Fibers.git
cd ..
mkdir OpenFOAM
cd OpenFOAM
git clone https://github.com/OpenFOAM/OpenFOAM-5.x
git clone https://github.com/OpenFOAM/Thirdparty-5.x
```

Note: If you wish to make edits to the wiki submodule, you will need to checkout the master branch.

## Building OpenFOAM-5.x

You can find a detailed explanation of how to build OpenFOAM [here](https://openfoam.org/download/source/third-party-software/).

Below is a simplified explanation of the instructions.

Source the bash file in OpenFOAM to set your enviroment.

```bash
cd ~/Programs/OpenFOAM/OpenFOAM-5.x
source etc/bashrc
```

If your environment is set up correctly and you have the needed binaries and headers, you should just be able to run Allwmake.

```bash
./Allwmake
```

If you experience any build errors, please check the linked page to go over the detailed instructions.

## Building LIGGGHTS

Please see the LIGGGHTS [wiki](https://github.com/schrummy14/LIGGGHTS_Flexible_Fibers/wiki/how_to_install) for more detailed instuctions.

Below is a summary.

```bash
cd ~/Programs/LIGGGHTS/LIGGGHTS_Flexible_Fibers
cd src
make -j4 auto
```

NOTE: You may switch out the "4" with the number of phyiscal cpu cores your computer has.

## Building LPP

This may not be needed but is a prerequrement to CFDEM.

```bash
cd ~/Programs/LIGGGHTS
git clone git://github.com/CFDEMproject/LPP.git lpp
```

## Building CFDEM

You first need to set the terminal enviroment variables. Create a bashrc file.

```bash
cd ~/Programs/CFDEM/CFDEMcoupling-PUBLIC-5.x
touch bashrc
```

Open the bashrc file and add the following lines (or edit your file to your likings).

```text
#================================================#
#- source cfdem env vars
export WM_NCOMPPROCS=4
export CFDEM_VERSION=PUBLIC
export CFDEM_PROJECT_DIR=$HOME/Programs/CFDEM/CFDEMcoupling-$CFDEM_VERSION-$WM_PROJECT_VERSION
export CFDEM_PROJECT_USER_DIR=$HOME/Programs/CFDEM/$LOGNAME-$CFDEM_VERSION-$WM_PROJECT_VERSION
export CFDEM_bashrc=$CFDEM_PROJECT_DIR/src/lagrangian/cfdemParticle/etc/bashrc
export CFDEM_LIGGGHTS_SRC_DIR=$HOME/Programs/LIGGGHTS/LIGGGHTS_Flexible_Fibers/src
export CFDEM_LIGGGHTS_MAKEFILE_NAME=auto
export CFDEM_LPP_DIR=$HOME/Programs/LIGGGHTS/lpp/src
. $CFDEM_bashrc
#================================================#
```

Now source the bash file and build cfdem

```bash
source .bashrc
cfdemCompCFDEMall
```
