[Work in progress] The Adriatic Sea presents an anticlockwise circulation which is strongly influenced by the freshwater inputs injected by the rivers along the northern coast, in particular the Po river. We simulate the three-dimensional Adriatic circulation during energetic autumn conditions, characterized by a strong discharge of the Po river. We take a step toward a more realistic simulation compared to the previous tutorial. In fact we use real data from reanalysis or observations to reproduce the sea circulation in November 2020. The Po river data, namely the discharge and the temperature, are recorded by ARPAE https://simc.arpae.it/dext3r/. Additionally we use realistic atmospheric conditions taken from the ERA5/CERRA reanalysis database. At the Otranto Strait, the sea level, temperature, salinity and currents are imported from the CMEMS reanalysis. Both stratification and thermal effects are important in the simulation of the river plume, of the associated coastal current and of the density-driven circulation. As a consequence, the mathematical model is based on the multilayer shallow water equations for a stratified flow. We use standard physical parametrizations. The mesh is very coarse with 14388 elements and 26410 nodes, however it is refined close to the coast to capture low salinity fronts and coastal currents that develop on the west coast.

We will see how to create a minimal simulation for this realistic basin-scale model. We start by showing how to prepare the input data, how to run SHYFEM, finally how to postprocess the results.

## Compilation options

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
MPI is optional unless domain is very large.

## Test directory structure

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
The grid can be downloaded here: def7_geo.grd
Is an unstructured grid of the whole Adriatic Sea.
Which can be plotted as:
````
shyplot grid/def7_geo.grd 
````

The grid can be visualized using this commands:
````
open plot.ps
gs plot.ps
okular plot.ps
````

<img width="800" height="900" alt="out_bathymetry_grid_5" src="https://github.com/user-attachments/assets/173ce391-d0a4-4258-8593-4d683222e2e5" />

## Data acquisition and preparation
This section is new compared to Venice. It is essential.

### Po River discharge and temperature from ARPAE SIMC


https://simc.arpae.it/dext3r/

Download:
Discharge (m³/s)
Water temperature (°C)
Station: Pontelagoscuro

After receiving the data via email, you will need to convert it. The data from Dext3r have this format:
````
    Arpae-SIMC

    Boretto
    Inizio validità (UTC),Fine validità (UTC),Temperatura dell'acqua istantanea (°C)

    Boretto
    Inizio validità (UTC),Fine validità (UTC),Portata media giornaliera (M**3/S)
    1990-12-31 00:00:00+00:00,1991-01-01 00:00:00+00:00,838.27
    1991-01-01 00:00:00+00:00,1991-01-02 00:00:00+00:00,806.68
    1991-01-02 00:00:00+00:00,1991-01-03 00:00:00+00:00,790.0
    ...
````
the CSV to a text file in SHYFEM format with date and time as: yyyy-mm-dd::HH:MM:DD, follow by the variable of the file, no headers are needed, for the water discharge:
````
    2020-11-01::00:00:00 2129.84
    2020-11-02::00:00:00 1821.98
    2020-11-03::00:00:00 1617.5
    2020-11-04::00:00:00 1494.29
    2020-11-05::00:00:00 1400.68
    2020-11-06::00:00:00 1324.19
    2020-11-07::00:00:00 1269.32
    2020-11-08::00:00:00 1238.58
    2020-11-09::00:00:00 1215.26
    ...
````

Convert to SHYFEM river format, can be done manually to match the SHYFEM data format, or by using a Python script e.g. 
````
    python3 dext3r2shyfem.py dexter-8c09b513-a50b-4a17-9708-db683d012442.csv adriatic_discharge_2020.dat "3"
````
This will give the river disharge file 'adriatic_discharge_2020.dat', the same can be done for the temperature file. Given that we are dealing with freshwater the salinity will be constant at 0.1 [PSU]. Then reference in STR is done to this river files in the Booundary Section.

<img width="800" height="600" alt="river_discharge_Po" src="https://github.com/user-attachments/assets/8a1348ec-f747-4717-a707-3918e8cbfaf9" />

### Atmospheric forcing from CERRA reanlysis

Atmospheric forcing data, for basin-scale simulations are typically obtained from large-scale reanalysis datasets such ERA5 or CERRA. In this tutorial we will use CERRA data. The data can be downloaded from the Copernicus Climate Data Store (CDS): https://cds.climate.copernicus.eu/datasets/reanalysis-cerra-single-levels?tab=download. Data may be retrieved either through the web interface or via the CDS API (````cdsapi````) using a Python script. Example scripts are provided on the same webpage after manual variable selection. It is mandatory to organize the downloaded variables into three separate files. One file must contains the wind information necessary to compute the air-sea momentum flux and the the meas-sea-level pressure:
- ````10m wind direction````
- ````10m wind speed````
- ````Mean sea level pressure````

A second file must contains the following variables that are necessary to compute the air-sea heat flux:
- ````surface solar radiation downwards````
- ````2m temperature````
- ````2m relative humidity````
- ````total cloud cover````

To include air–sea mass flux (precipitation), download a third file containing:
- ````total_precipitation````

When selecting data from the CDS, choose: Data type ````Reanalysis```` and Product type ````Analysis````. Additionally, specify the ````Year````, ````Month````, ````Day````, and ````Time```` according to your application.

SHYFEM does not support structured NetCDF input files directly. Instead, it requires binary files with the ````.fem```` extension, where atmospheric data are already interpolated onto the SHYFEM unstructured grid. To convert CERRA data into SHYFEM-compatible format, the following steps are required:
- interpolation onto the SHYFEM grid
- conversion of units to SHYFEM conventions.
- renaming of variables according to SHYFEM standards.

These operations can be performed with the ````nc2fem```` tool. To view all available options, run:

````
nc2fem -h
````

For this tutorial, the following unit conversions are required: the atmospheric temperature to degrees Celsius, the surface solar radiation from Joules per area $J m^{-2}$ to Watt per area $W m^{-2}$, total cloud cover from percentage to a $0-1$ range, and precipitation from $kg m^{-2} day^{-1}$ to $kg m^{-2} hours^{-1}$. The following bash file you can find an example on how to convert the downloaded CERRA data files into SHYFEM input files:

````
####################################################
# Convert nc to fem
####################################################
echo "-----------------------------------------------"
echo "  Convertig CERRA netcdf to fem format - $var"
echo "-----------------------------------------------"
if [ $var == 'wind' ]; then
    ./nc2fem -unform -vars si10,wdir10,msl -descrp  windspeed,winddir,airp $ofile.nc
elif [ $var == 'heat' ]; then
    cdo -O expr,'t2m=t2m-273.15;ssrd=ssrd/3600.;r2=r2;tcc=tcc/100' $ofile.nc tmp.nc
    ./nc2fem -unform -vars ssrd,t2m,r2,tcc -descrp srad,airt,rhum,cc tmp.nc
    rm tmp.nc
elif [ $var == 'rain' ]; then
    ./nc2fem -unform -fact 24 -vars tp -descrp rain $ofile.nc
fi
````
The ````-vars```` and ````-descrip```` option allows to convert the variables the name, ````-offset```` and ````-fact```` permits simple unit conversion. Note that preprocessing can also be performed using external tools such as ````cdo````. In this example, a mixed workflow is adopted, combining ````cdo```` operations with the SHYFEM tool ````nc2fem````.


### Open boundary conditions from CMEMS reanlysis

Products:
* tfile="med-cmcc-tem-rean-d"
* sfile="med-cmcc-sal-rean-d"
* lfile="med-cmcc-ssh-rean-h"
* vfile="med-cmcc-cur-rean-d"


Download via Copernicus Marine Toolbox:

copernicusmarine subset \
  --dataset-id med-cmcc-tem-rean-d \
  --start-date 2020-11-01 \
  --end-date 2020-12-31 \
  --min-lon 12 --max-lon 20 \
  --min-lat 39.5 --max-lat 46 \
  --output tem.nc


Repeat for salinity, currents, ssh.

4. Conversion to SHYFEM format

Use:

nc2fem


Example:

nc2fem -var temp -grid GRID/adriatic_mesh.grd tem.nc tem.fem
nc2fem -var salt -grid GRID/adriatic_mesh.grd sal.nc sal.fem
nc2fem -var u    -grid GRID/adriatic_mesh.grd cur.nc u.fem
nc2fem -var v    -grid GRID/adriatic_mesh.grd cur.nc v.fem
nc2fem -var ssh  -grid GRID/adriatic_mesh.grd ssh.nc ssh.fem


Explain:

vertical interpolation

temporal interpolation

consistency with STR time window

## The configuration file

We have to prepare the configuration file that in SHYFEM has an extension ````.str````. A minimal file will be shown here, you can try to modify it and test different physics and numerics. 

### The section ````title````

The configuration file should always start with a title section. Here we set a long name that describes the simulation and a shorter one. The latter is used to name the output files. The grid must be provided here:
````
$title
        venice_lagoon
        venlag
        GRID/venlag62
$end
````

### The section ````para````

The para section specifies the simulation start/final time, the timestep, all the model, physics and the numerical options.
We start by providing the initial and final dates of the simulation:
````
&para
        date   = '2014-08-01'   time   = 0
        itanf  = '2014-08-01'   itend  = '2014-08-02'
````

### The Boundary section
Nodes from East to West