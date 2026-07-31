[Work in progress] The Adriatic Sea presents an anticlockwise circulation which is strongly influenced by the freshwater inputs injected by the rivers along the northern coast, in particular the Po river. We simulate the three-dimensional Adriatic circulation during energetic autumn conditions, characterized by a strong discharge of the Po river. We take a step toward a more realistic simulation compared to the previous tutorial. In fact we use real data from reanalysis or observations to reproduce the sea circulation in November 2020 (for this specific tutorial, reference data to be downloaded will be from 2020-11-01 to 2021-01-01, so a total of 2 months). The Po river data, namely the discharge and the temperature, are recorded by ARPAE https://simc.arpae.it/dext3r/. We use realistic atmospheric conditions taken from the ERA5/CERRA reanalysis database. At the Otranto Strait, the sea level, temperature, salinity and currents are imported from the CMEMS reanalysis. Both stratification and thermal effects are important in the simulation of the river plume, of the associated coastal current and of the density-driven circulation. As a consequence, the mathematical model is based on the multilayer shallow water equations for a stratified flow. We use standard physical parametrizations. The mesh is very coarse with 14388 elements and 26410 nodes, however it is refined close to the coast to capture low salinity fronts and coastal currents that develop on the west coast.

We will see how to create a minimal simulation for this realistic basin-scale model. We start by showing how to prepare the input data, how to run SHYFEM, finally how to postprocess the results.

# Compilation options

For this test, no additional libraries are required for compilation beyond the default ones. However, we will exploit multiple machines connected via MPI to parallelize the computation. In this setup, the mesh and the degrees of freedom are distributed; that is, each processor stores only a portion of the cells and associated degrees of freedom. No processor has access to the entire mesh and to the solution arrays.
To run SHYFEM on distributed architecture, in the ````Rules.make```` file, 
 
The standard options in the ````Rules.make```` file are just fine. We will use the GOTM library, so assure that ````GOTM = true````. Although not strictly necessary, we will also show how to transform the output file to the netcdf format. In this case you need the NETCDF library installed somewhere in your system. In the ````Rules.make```` file, set ````NETCDF = true````. Normally this is enough since the place where the netcdf files reside can be found automatically. However, if the libraries are in some non standard place the directory where the NETCDF files reside (include and libraries) must also be  indicated. You can normally find the directory by one of the following commands:
````
ldconfig -p | grep libnetcdff
whereis libnetcdff
locate libnetcdff
````
Append the result to ````NETCDFDIR```` in the ````Rules.make```` file. Then compile SHYFEM.

Identical to the Venice example: link to -> Three‐dimensional-Venice-lagoon

Required:
````
GOTM = true
NETCDF = true
````
Verify NetCDF:
````
ldconfig -p | grep libnetcdff
````
Then compile SHYFEM normally.

Grid partition and MPI are optional. But we will use both, since this test case have 26410 elements. To check that use have Fortran compiler and MPI, you can simply run this command in the terminal:
````
for c in gfortran mpif90; do p=$c; [ $c = mpif90 ]&&p=mpich; command -v $c>/dev/null||{ sudo apt update&&sudo apt install -y $p; }; done
````
This last command checks if you have installed the necessary tools, and if not, it installs them.

And for METIS, the user can implement the following code in a bash file, we first recommend to change 'tst' to the current directory of installation, since this will also be used for the Rules.Make:
````
#!/bin/bash
set -e
tst="..."
M="$tst/models/METIS-1"
S="$M/metis-5.1.0"
I="$tst/models/metis_install"
[ -d $M ]||git clone https://github.com/xijunke/METIS-1.git $M
cd $M
[ -f metis-5.1.0.tar.gz ]&&tar -xzf metis-5.1.0.tar.gz
cd $S
make clean; make config; make -j$(nproc)
mkdir -p build/Linux-x86_64
rm -rf $I; mkdir -p $I/include $I/lib
find . -name "*.h" -exec cp {} $I/include/ \; 2>/dev/null
find . -name "*.so*" -o -name "*.a" -exec cp {} $I/lib/ \; 2>/dev/null
find build -name "*.so*" -o -name "*.a" -exec cp {} $I/lib/ \; 2>/dev/null
find programs -name "*.so*" -o -name "*.a" -exec cp {} $I/lib/ \; 2>/dev/null
[ -f $I/include/metis.h ]&&[ -n "$(find $I/lib -name '*metis*')" ]||exit 1
````
The previous shell script downloads METIS from GitHub, then compiles it, at the end checks if all was installed correctly.

# Test directory structure

Create a clean directory with folders to download data, for the converted inputs, the grid and the simulations:
````
mkdir -p adriatic_po_2020/{grid,input,bin,sims}
cd adriatic_po_2020
````

Link executables:
````
ln -s /path/to/shyfem/bin/shyfem shyfem
ln -s /path/to/shyfem/bin/shyelab shyelab
ln -s /path/to/shyfem/bin/shyplot shyplot
ln -s /path/to/shyfem/bin/nc2fem nc2fem
````

# Grid
The grid can be downloaded here: [def7_geo.grd](https://github.com/alepaladio/shyfem-tools/blob/master/shyfem/example_files/def7_geo.grd)
Is an unstructured grid of the whole Adriatic Sea.
Which can be plotted as:
````
./shyplot grid/def7_geo.grd 
````

The grid can be visualized using this commands:
````
open plot.ps
gs plot.ps
okular plot.ps
````

<img width="800" height="800" alt="out_bathymetry_grid_5" src="https://github.com/user-attachments/assets/173ce391-d0a4-4258-8593-4d683222e2e5" />

## Data acquisition and preparation
Compared to the previous Venice tutorial in which a synthetic tidal wave and constant temperature and salinity values were prescribed, here we take advantage of global/regional models, by downloading the data based on our area of interest. The following steps are essential for this.

### Po River discharge and temperature from ARPAE SIMC
River discharge is one of the main variables here, given that it will generate an horizontal push and drive the waters along the coast. For this case we will obtain the data from the Agenzia Regionale per la Prevenzione, l'Ambiente e l'Energia dell´Emilia-Romagna (Arpae). The data can be download from: ````https://simc.arpae.it/dext3r/````. From this you will get the Discharge (in m³/s, variable name in dext3r: Portata media giornaliera), Water temperature (in °C, variable name in dext3r: Temperatura dell'acqua istantanea), both from the station in Pontelagoscuro, which will be our river boundary. For this test case we will be using the dates from 2020-11-01 to 2021-01-01, so a total of 2 months.

After receiving the data via email, you will need to convert it. The data from Dext3r have this format:
````
    Arpae-SIMC

    Pontelagoscuro
    Inizio validità (UTC),Fine validità (UTC),Temperatura dell'acqua istantanea (°C)
    2020-10-31 00:00:00+00:00,2020-11-01 00:00:00+00:00,25.52
    2020-11-01 00:00:00+00:00,2020-11-02 00:00:00+00:00,25.84
    2020-11-02 00:00:00+00:00,2020-11-03 00:00:00+00:00,25.98
...
    Arpae-SIMC

    Pontelagoscuro
    Inizio validità (UTC),Fine validità (UTC),Portata media giornaliera (M**3/S)
    2020-10-31 00:00:00+00:00,2020-11-01 00:00:00+00:00,2533.52
    2020-11-01 00:00:00+00:00,2020-11-02 00:00:00+00:00,2129.84
    2020-11-02 00:00:00+00:00,2020-11-03 00:00:00+00:00,1821.98
    ...
````
In SHYFEM a simple text file (with the correct format) can be used to impose river boundary conditions, the SHYFEM format for date and time is: ````yyyy-mm-dd::HH:MM:DD````, follow by the variable of the file, no headers are needed (but lines starting with # are treated as comments). For the water discharge we show this example of the correct format file:
````
    2020-11-01::00:00:00 2129.84
    2020-11-02::00:00:00 1821.98
    2020-11-03::00:00:00 1617.5
    ...
````

Convert to SHYFEM river format, can be done manually to match the SHYFEM data format by using a text editor (e.g. gedit, vim, notepad++, excel) or if user is more experienced, using a Python script that is build easily with AI e.g. 
````
    python3 dext3r2shyfem.py dexter-8c09b513-a50b-4a17-9708-db683d012442.csv adriatic_discharge_2020.dat "3"
````
This will give the river disharge file 'adriatic_discharge_2020.dat', the same can be done for the temperature file (Python file for conversion can be downloaded here [dext3r2shyfem.py](https://github.com/alepaladio/shyfem-tools/blob/master/shyfem/example_files/dext3r2shyfem.py) ). Given that we are dealing with freshwater the salinity will be constant at 0.1 [PSU]. Then reference in STR is done to this river files in the Boundary Section.

<img width="800" height="600" alt="river_discharge_Po" src="https://github.com/user-attachments/assets/8a1348ec-f747-4717-a707-3918e8cbfaf9" />

### Atmospheric forcing from CERRA reanlysis

Atmospheric forcing data, for basin-scale simulations are typically obtained from large-scale reanalysis datasets such ERA5 or CERRA. In this tutorial we will use CERRA data. The data can be downloaded from the Copernicus Climate Data Store (CDS): https://cds.climate.copernicus.eu/datasets/reanalysis-cerra-single-levels?tab=download. Data may be retrieved either manually through the web interface or via the CDS API (````cdsapi````) using a Python script. In case you want to use the python API, example scripts are provided on the same webpage after manual variable selection. It is mandatory to organize the downloaded variables into three separate files. We also advice to download the months and data every 3 hours, then the model will interpolate using this available values, into the model time. One file must contains the wind information necessary to compute the air-sea momentum flux and the the meas-sea-level pressure:
- ````10m wind direction````
- ````10m wind speed````
- ````Mean sea level pressure````

A second file must contains the following variables that are necessary to compute the air-sea heat flux:
- ````surface solar radiation downwards````
- ````2m temperature````
- ````2m relative humidity````
- ````total cloud cover````

To include air–sea mass flux (precipitation), download a third file containing:
- ````total precipitation````

When selecting data from the CDS, choose: Data type ````Reanalysis```` and Product type ````Analysis````. Additionally, specify the ````Year````, ````Month````, ````Day````, and ````Time```` according to your application. For this tutorial dates are from 2020-11-01 to 2021-01-01, so a total of 2 months.

SHYFEM does not support structured NetCDF input files directly. Instead, it requires binary files with the ````.fem```` extension. To convert CERRA data into SHYFEM-compatible format, the following steps are required:

- conversion of units to SHYFEM conventions.
- renaming of variables according to SHYFEM standards.

These operations can be performed with the ````nc2fem```` tool. To view all available options, run:

````
./nc2fem -h
````

For this tutorial, the following unit conversions are required: the atmospheric temperature to degrees Celsius, the surface solar radiation from Joules per area $J m^{-2}$ to Watt per area $W m^{-2}$, total cloud cover from percentage to a $0-1$ range, and precipitation from $kg m^{-2} day^{-1}$ to $kg m^{-2} hours^{-1}$. The following bash file you can find an example on how to convert the downloaded CERRA data files into SHYFEM input files:

````
# Wind file
./nc2fem -unform -vars si10,wdir10,msl -descrp  windspeed,winddir,airp ${cerra_wind_file}.nc 
mv out.fem ${cerra_wind_file}.fem
# Heat file, convert units using CDO, then convert to FEM format
cdo -O expr,'t2m=t2m-273.15;ssrd=ssrd/3600.;r2=r2;tcc=tcc/100' ${cerra_heat_file}.nc  tmp.nc
./nc2fem -unform -vars ssrd,t2m,r2,tcc -descrp srad,airt,rhum,cc tmp.nc
rm tmp.nc
mv out.fem ${cerra_heat_file}.fem
# Precipitation file
./nc2fem -unform -fact 24 -vars tp -descrp rain ${cerra_rain_file}.nc 
mv out.fem ${cerra_rain_file}.fem

````

The ````-vars```` and ````-descrip```` option allows to convert the variables the name, ````-offset```` and ````-fact```` permits simple unit conversion. Note that preprocessing can also be performed using external tools such as ````cdo````. In this example, a mixed workflow is adopted, combining ````cdo```` operations with the SHYFEM tool ````nc2fem````.

Before proceeding you can check the fem files by plotting them with the ````shyplot```` tool. To inquiry the variable to plot append the name of the file, for example for the file containing information for the heat flux:
````
./shyplot ${cerra_heat_file}.fem
 total number of available variables:            4
    varnum     varid      varname
         1        22      solar radiation
         2        23      air temperature
         3        24      humidity (relative)
         4        25      cloud cover
````
Then plot the fem file:
````
./shyplot -varid 23 ${cerra_heat_file}.fem apn_adriatic_sea.str
````
You obtain a pdf file named ````plot.ps````. As seen in the previous tutorial, the file ````apn_adriatic_sea.str```` allows to fine tuning the plot choosing the colorbar, the contour lines, the plot area and other options. As an example, we provide a nice template for the air temperature which uses the inferno colorbar. The number of contour lines is specified through ````niso````. If ````niso```` is high the labels on the color bar become unreadable. Therefore you can use ````nctick```` to write only some of the values to the color bar.

<img width="650" height="900" alt="wind" src="https://github.com/user-attachments/assets/620b781d-9896-4a90-86da-4ab6c2029fb7" />

### Open boundary conditions from CMEMS reanlysis

At the Otranto Strait we retrieve the boundary conditions from the regional reanalysis CMEMS. For our simulation, the required variables are: 

- ````Sea level, hourly````
- ````Currents, daily````
- ````Salinity, daily````
- ````Temperature, daily````

Each variable should be downloaded as a separate file. Data may be retrieved either manually through the web interface or the download procedure can be automated using the Copernicus Marine Toolbox. To proceed with the manual download, access the CMEMS webpage at https://data.marine.copernicus.eu/product/MEDSEA_MULTIYEAR_PHY_006_004/services. After selecting the variables, the geographic area, the time and depth ranges of interest, download one file for each variable. Alternatively, the Copernicus Marine Toolbox can be used to automate the procedure. Example scripts, based on the manual selection, are available on the same webpage.

As for the atmospheric forcing, a conversion to the SHYFEM compatible input format ````.fem```` is necessary. This is realized with the ````nc2fem```` tool. In this case, it is sufficient to specify the CMEMS variable name, SHYFEM will automatically recognize it and change its description to the SHYFEM convention:

````
./nc2fem -unform -vars zos ${cmems_ssh_file}.nc
mv out.fem ${cmems_ssh_file}.fem
./nc2fem -unform -vars uo,vo ${cmems_currents_file}.nc
mv out.fem ${cmems_currents_file}.fem
./nc2fem -unform -vars thetao ${cmems_temperature_file}.nc
mv out.fem ${cmems_temperature_file}.fem
./nc2fem -unform -vars so ${cmems_salinity_file}.nc
mv out.fem ${cmems_salinity_file}.fem
````

For the boundary conditions a further step is necessary to avoid dangerous inconsistencies between the land areas of the CMEMS dataset (where values are NaN) and the SHYFEM land boundary. Specifically, CMEMS data must be extrapolated over land pixels that fall within the SHYFEM domain. This is performed with the tool ````femelab```` together with the ````-regexpand 0```` option:

````
femelab -out -regexpand 0 ${cmems_ssh_file}.fem
femelab -out -regexpand 0 ${cmems_currents_file}.fem
femelab -out -regexpand 0 ${cmems_salinity_file}.fem
femelab -out -regexpand 0 ${cmems_temperature_file}.fem
````

Now all the input file are generated in the correct format.

## The configuration file

We have to prepare the configuration file that in SHYFEM has an extension ````.str````. This file has already been presented in the Venice Lagoon tutorial. Here, we only discuss the parameters that were not previously introduced.

### The section ````title````

The configuration file should always start with a title section. Here we set a long name that describes the simulation and a shorter one. The latter is used to name the output files. The grid must be provided here:
````
$title
	Adriatic Sea with Po discharge nov-dec 2020 - Wiki
        adrpo_nov_2020
	../grid/def7_geo.grd
$end
````

### The section ````para````

The para section specifies the simulation start/final time, the timestep, all the model, physics and the numerical options. The time-related settings (initial and final times, time-stepping options, and output frequency) have already been discussed. Two additional output frequencies have been introduced: one with the suffix ````flx````, used to output the solution along a cross-section, and another with the suffix ````rst````, used for restart files. Both outputs will be discussed later.

````
&para

        date   = '2020-01-01::00:00:00'     time   = 000000
        itanf  = '2020-11-01::01:00:00'     itend = '2020-12-31::23'

        itsplt = 2  coumax = 0.90     idtsyn = '1h'
      
        idt    = '50s'          idtmin = 0.1

        itmout = '2020-11-01::02:00:00'     idtout = '1h' 
        itmext = '2020-11-01::02:00:00'     idtext = '1h'
        itmcon = '2020-11-01::02:00:00'     idtcon = '1h'
        itmflx = '2020-11-01::02:00:00'     idtflx = '1h'      
        itmrst = '2020-11-01::02:00:00'     idtrst = '700h'
````

We move to the model, with a series of parameters that activate/deactivate certains term in the shallow water model. This can be useful in idealized studies but not here since we want to run the full model. We set no linearizations in the mass equation ````iclin=1```` and we include non-linear advection in the momentum equation as well ````ilin=1````. Thermal effects driven by density gradients must be considered when river freshwater interacts with coastal waters. These effects are included by computing the so-called internal pressure gradient term in the model (i.e., setting ````ibarcl = 1````). The density is computed from both salinity and temperature that are included into the model with ````itemp=1```` and ````isalt=1````. We activate also horizontal diffusivity for salinity and temperature with the horizontal diffusion parameter ````shpar```` and ````thpar````. The horizontal diffusivity is set to 0.2.


````
        iclin  = 0  ilin   = 0
        ibarcl = 1  
        isalt  = 1  shpar  = 0.2
        itemp  = 1  thpar  = 0.2
````

Next come the physics. Bottom friction is computed using boundary layer theory (````ireib=6````) by prescribing the roughness length (````czdef = 0.006````), which is more appropriate for multi-layer models. This formulation is implemented in SHYFEM, the drag coefficient is dynamically computed from the bottom roughness length ````λ```` and the local water depth ````H````, allowing a physically consistent representation of bottom stress under varying flow conditions:
````C=[ 0.4 / log⁡((λ+0.5H)/λ) ]^2```` and the friction term is expressed as: ````R=C (|u|/H)````. 
This formulation is also suitable for shallow and morphologically complex environments such as river branches and coastal lagoons (Maicu et al., 2018; Bellafiore et al., 2019).

For surface momentum forcing, SHYFEM implements the standard quadratic bulk formula. With ````itdrag = 4````, the wind drag coefficient is computed by the COARE3 air–sea physics package. Since the CERRA wind data has been provided in Cartesian components, we select ````iwtype = 1```` to read the wind in Cartesian coordinates (m/s), rather than in polar form. For the parametrization of surface heat fluxes, the COARE3 formulation is selected (````iheat = 6````). Note that ````itdrag = 4```` is only permitted when ````iheat = 6````. Surface mass fluxes, in particular evaporation, can be included with ````ievap=1```` and it is parametrized internally. These parametrization require additional data, which, as shown in the Venice Lagoon tutorial, are provided in a separate section. Vertical viscosity and diffusivity are computed using the well-known GOTM turbulence model (iturb = 1), which represents the state of the art available in SHYFEM. The GOTM scheme requires a configuration file, which is also provided in the data section.

````
        ireib  = 6  czdef  = 0.006
        iwtype = 1  itdrag = 4

        iheat  = 6  hdecay = 2      botabs = 0

        ievap = 1
      
        iturb = 1
````

### The section ````bound````

Two open boundaries are present. One section per boundary is needed. The first boundary is the Otranto strait at which we set the water level, salinity, temperature and currents. The nodes go from East to West:
````
$bound1
          kbound = 41099, 41107 41114 41120 41128 41134 41143 41150 41159 41167 
            41174 41180 41187 41192 41199
          ibtyp  = 1
          boundn = '../input/adr/ssh_bnd_20201101-20210101.fem'
          saltn  = '../input/adr/sal_bnd_20201101-20210101.fem'
          tempn  = '../input/adr/tem_bnd_20201101-20210101.fem'
          vel3dn = '../input/adr/cur_bnd_20201101-20210101.fem'
          tnudge = 1800
$end
````
The second open boundary have the river discharge, river temperature and salinity.
````
$bound2     ----  PO a Pontelagoscuro  ----
        kbound = 43058 43630
        ibtyp  = 2
        boundn = '../input/rivers/discharge_po_pontelagoscuro.dat'
        tempn  = '../input/rivers/temperature_po.dat'
        salt   = 0.1
$end
````
In SHYFEM there are 2 types of boundaries: levels and discharge. For this tutorial we are using both separately, water levels (ibtyp=1) for the sea open boundary (CMEMS dataset) and discharge (ibtyp=2) for the river. For sality (saltn), temperature (saltn) and currents (vel3dn), SHYFEM reads the files that contain the values for the respective boundary condition. 

### The section ````name````
This section links external atmospheric forcing files and the turbulence model for the current simulation.
````
gotmpa = '../input/gotmturb.nml'
wind    = '../input/meteo/wind_CERRA_20191201-20201231.fem'
qflux   = '../input/meteo/heat_CERRA_20191201-20201231.fem'
rain    = '../input/meteo/rain_CERRA_20191201-20201231.fem'
````

### The section ````extra````
This section defines point time-series output locations. Note that the point outputs will not have this name, but a continuous numbering based on this list, also depending on your configuration file you will get hydrodynamics and tracers outputs. For each declared observation point you need the number of the node in the grid, a space and a name: ```#Node #Name```. Here is the example for the tutorial:
````
$extra
        43678 '1_Ravenna'
        43708 '2_Porto_Garibaldi'
        40476 '3_NorthAdriatic_Centre'
$end
````

### The section ````flux````
This section defines a cross-sectional flux diagnostic. As with the previous section, the output will follow the list order, not the name, the difference here is that to obtain a cross section you have to declare the points following the order you are giving. A list of nodes is giving separating them by a space, and finishing with a name:  ```#Node #Node #Node #Node... #Name```. Here is the example for the tutorial, in this example we do the cross-section in the norther part of the Adriatic:
````
$flux
  43820 39332 42539 42098 43208 39424 44213 40103 39601 39302 43631 41726
  41121 39518 44202 40083 39814 40089 40476 40606 41677 40099 44053 40247
  42261 43928 43278 40789 'nort_adriatic'
$end
````
Note that there is a maximum length that SHYFEM can read in the input files, that is why we keep the number of columns below 120 characters.

---

# Running the model

Once the STR file is complete, run without parallel:

```
./shyfem adrpo_nov_2020.str
```

Since this is not a tutoral on compilation, you can follow the manual to compile SHYFEM, the do a soft link from bin/shyfem to your current folder (from the installation folder of SHYFEM), and you can run it with ```./```, in any case, you can find the manual here: https://github.com/georgu/shyfemcm-ismar/blob/main/docs/shyfem_manual.pdf.

To run SHYFEM using METIS and MPI use the following command, where 'N' is the number of cores to be use in the simulation:

```
mpiexec -np N ./shyfem adrpo_nov_2020.str
```
If in doubt with the number of cores in your computer, in ubuntu use the command ```nproc``` in the terminal, this is the total number of cores available for your simulation. 

The model produces:

* `adrpo_nov_2020.hydro.shy` -> Water level and currents (Water Level varid=1, Velocity varid=2)
* `adrpo_nov_2020.ts.shy` -> Temperature and salinity (Salinity varid=11, Temperature varid=12)
* `adrpo_nov_2020.ext` -> Observation points
* `adrpo_nov_2020.flx` -> Cross-sections
* `adrpo_nov_2020.rst` -> Restart file

---

# Restart capability

If the simulation stops or must be continued:

1. Modify `itanf` to restart time
2. Set:

```
irestart = 1
```

3. Provide correct restart file

This allows to restart a simulation from a desired point, or in case simulation fails, then the rest can be run from this point on.

---

# Post-processing reminder

Hydrodynamics:

```
./shyplot -varid 2 -layer 1 adrpo_nov_2020.hydro.shy
```

Surface salinity:

```
./shyplot -varid 11 -layer 1 adrpo_nov_2020.ts.shy
```

Convert to NetCDF:

```
./shyelab -outformat nc -reg 1000 adrpo_nov_2020.hydro.shy
```

---

# Post-processing with python:

The Python post‑processing tools (available in the shyfem-tools repository) are designed to simplify the analysis of your SHYFEM output. Starting from the model's NetCDF files, the toolkit allows you to extract data along a river or a custom transect defined from a shapefile. You can then create standard visualizations, such as 2D vertical cross‑sections of salinity and temperature, with options for customizing depth ranges and time steps. This workflow, from data extraction to plotting, is demonstrated in the [shyfem-tools/test_example_adriatic.py](https://github.com/alepaladio/shyfem-tools/blob/master/test_example_adriatic.py) script, helping to reproduce the plots for the Adriatic case.

<img width="1258" height="989" alt="output" src="https://github.com/user-attachments/assets/dfa99946-3ded-41ee-bd03-cad6dd18e13f" />


