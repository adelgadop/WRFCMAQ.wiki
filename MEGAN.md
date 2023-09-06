Megan consists of three parts:

* **prepmegan4cmaq**: A bunch of FORTRAN programs to calculate the MEGAN Input files from global files to regional domains setting up to CMAQ. They are all executed in the shell providing a name list for in- and output folders and parameters. Some Datasets are Hardcoded in the FORTRAN code. If you want to alter, e.g., LAI data you must alter the source code and recompile it.
* **MEGAN_EFP**: Scientific preprocessor in Python.
* **MEGAN** (itself): More sophisticated FORTRAN programs containing the scientific core of MEGAN and the preprocessor for meteorology data and the chemistry mechanism. Every part of MEGAN is its own full FORTRAN program with its run script. At the end, a CMAQ-compatible netCDF file is written.

## How to compile
1. Set the correct compiler and library modules (might be different for other IOAPI versions or systems).
2. compilers/intel/2019.4.243
3. intelmpi/2019.4.243
4. hdf5/1.10.5
5. netcdf/4.7.0
6. applications/python/3.8

Copy the `mwe_megan.tar` located in the directory `/gpfs/work/M3HOME/models/MEGAN/` to your work directory.

## **`prepmegan4cmaq`**
`prepmegan4cmaq` are 4 (5) FORTRAN preprocessors. First, edit the `make_util` file and include the netCDF lib path:

```
cd ${your_directory}/mwe_megan/prepmegan4cmaq/src
vi make_util
```

```
setenv NETCDF /project/opt/software/netcdf/4.7.0/intel_2019.5/
```
Afterward, you should compile 4 submodules of prepmega4cmaq, typing the following commands:

```
./make_util prepmegan4cmaq_lai.x
./make_util prepmegan4cmaq_grwform.x
./make_util prepmegan4cmaq_ecotype.x
./make_util prepmegan4cmaq_cantype.x
```
## **MEGAN_EFP**
It's Python, there's nothing to do here.

## **MEGAN (CORE)**
Go to the directory `${yourdirectory}/mwe_megan/src`. Every program here must be compiled. They all depend on netCDF, IOAPI, and MPI. Some depend on program-specific includes. These paths must be set if MEGAN is used on another system or with another compiler. At first, we set the environment variable for the netCDF library path. Be careful when setting environment variables because the commands depend on the SHELL (export for bash and setenv for korn shell).

```
setenv NETCDF $NETCDFHOME/lib [for korn-shell]
export NETCDF=$NETCDFHOME/lib [for bash-shell]
```

In addition, we create a shell script called `setcase.csh` in the src directory. This script is already there, but you must modify the environment setting for MGNHOME according to your directory. Edit the script and copy it to the parent directory.

```
setenv MGNHOME ${yourdirectory}/mwe_megan
cp ./setcase.csh ./../
```

If you use the exact setup of compilers, IOAPI, and netCDF, you are not required to change a thing. If you use another version, you must edit every makefile in the src directory. You must adjust the FC, LIBS, and INCLUDE path. In some scripts, INCLUDE is named INCLD.

```
FC = mpiifort
LIBS = -L/gpfs/work/M3HOME/models/IOAPI_2019/Linux2_x86_64ifort/ -lioapi \
       -L/project/opt/software/netcdf/4.7.0/intel_2019.5/lib/ -lnetcdf -lnetcdff \
       -L/project/opt/intel/compilers_and_libraries_2019.4.243/linux/mpi/intel64/lib -lmpi

INCLUDE = -I/gpfs/work/M3HOME/models/IOAPI_2019/Linux2_x86_64ifort/ \
          -I/project/opt/software/netcdf/4.7.0/intel_2019.5/include \
          -I$(CURDIR) \
          -I/gpfs/work/M3HOME/models/IOAPI_2019/ioapi/fixed_src/
```

To compile MEGAN enter:

```
./make_all_programs.scr 64bit
```


