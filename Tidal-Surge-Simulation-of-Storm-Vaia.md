Storm surges are the sea-level changes produced when an atmospheric storm forces the ocean surface.
These changes are influenced by two main factors: the wind stress, which piles water against the coast, and the inverse-barometer response to the atmospheric pressure - the sea level rises when the pressure is low and vice versa.

In this test case we reproduce the surge triggered by Storm Vaia, an intense Mediterranean cyclone that raged at the end of October 2018 and caused devastating consequences to Italy and neighboring countries. Indeed, the northern Adriatic sea is especially prone to these events: it is shallow and semi-enclosed, so the Scirocco wind blowing from the south-east along the basin's main axis pushes water toward its closed northern end, where it piles up and floods Venice - the well-known "acqua alta" phenomenon. 

This simulation differs from the [previous example case](https://github.com/georgu/shyfemcm-ismar/wiki/Work-in-progress-%E2%80%90-Adriatic-Sea-circulation-under-high-Po-discharge) as it is ran over the whole Mediterranean sea.
Since we are now working at the basin scale, the tidal potential from celestial bodies becomes relevant too, and must be taken into consideration. As we are interested in the barotropic surge signal, we use the two-dimensional, depth-averaged shallow-water model. We are going to use a very coarse, 10024 nodes 17921 element Mediterranean mesh, refined in the Adriatic sea where the surge actually develops.

For your convenience, all the scripts used can be found in the appropriate ````testcases/examples```` folder in the [TOOLS](https://github.com/giunzione/shyfemcm-ismar/tree/main/testcases/examples/storm_surge_med/TOOLS) subfolder in this repository.
After the guided set-up, we'll run the simulations and see how to post-process the results.

# Compilation Options

SHYFEM is quite fast for depth-averaged calculations, but we are still going to run this program with parallel programming with ````mpi````.\
Important note: if ````mpi```` was already present in your system, do check the program version with ````ompi_info````, as 5.x.x versions force all mpi-dependent commands (such as ````shyplot```` and ````shyfem````) to run with ````mpirun```` or they won't resolve.\
In this guide we will assume you have the latest version installed (5.0.10 at time of writing), so all impacted commands will be ran with the aforementioned prefix.

In the ````Rules.make```` file, change ````PARALLEL_MPI = NODE````. For MPI, please check the installation of the Fortran compiler and of MPI itself with this command, that also installs any missing component as well.
````
for c in gfortran ompi_info; do p=$c; [ $c = ompi_info ]&&p="openmpi-bin libopenmpi-dev"; command -v $c>/dev/null||{ sudo apt update&&sudo apt install -y $p; }; done
````
We are also going to need the Metis library for correct partitioning of the mesh.
````
sudo apt install libmetis-dev
````
and later check ````PARTS = METIS```` and point ````METISDIR```` to the correct installation folder. Make sure that the ````NETCDF = true```` and the correct path is appended. It's good practice to check whether NetCDF is correctly installed. Do so by running the following. 
````
ldconfig -p | grep libnetcdff
````
Afterwards, compile SHYFEM.

# Test Directory 

As shown in the other examples, creating a separate test folder is recommended.
````
mkdir -p med_surge_testcase/{GRID,INPUT,sims}
cd med_surge_testcase
````
We are also going to need SHYFEM's executables, so let us link them in the new folder.
````
ln -s /path/to/shyfem/bin/shyfem shyfem
ln -s /path/to/shyfem/bin/shyelab shyelab
ln -s /path/to/shyfem/bin/shyplot shyplot
ln -s /path/to/shyfem/bin/femelab femelab
ln -s /path/to/shyfem/bin/grid grid
ln -s /path/to/shyfem/bin/nc2fem nc2fem
````

# Grid 
The test grid can be downloaded [here](https://github.com/giunzione/shyfemcm-ismar/tree/main/testcases/examples/storm_surge_med/GRID) in the ````testcases/examples/storm_surge_med```` folder of the repo.
It's a coarse grid of the Mediterranean Sea, with special attention on the Adriatic Sea.
The mesh can be visualized with 
````
./grid GRID/meditot_geo.grd
````
Just like in the other two examples, the grid can be plotted with 
````
mpirun -np 1 ./shyplot GRID/meditot_geo.grd
````
It can then be visualized with your preferred visualizer, such as:
````
open plot.ps
gs plot.ps
okular plot.ps 
````

# Data Acquisition & Preparation

We are going to set the boundary conditions first, namely at the Gibraltar Strait.
We fetch the data from Copernicus' [Atlantic-Iberian Biscay Irish ("IBI") Physics Reanalysis](https://data.marine.copernicus.eu/product/IBI_MULTIYEAR_PHY_005_002/description), accessible via Command Line with a Python Virtual Environment. 
After installing ````copernicusmarine```` and ````cdsapi```` and logging in with ````login````, we can finally request our desired data. 
To do so, it is recommended to create a simple json file with the request contents; else, a full command line based approach is also available on the site's [instructions page](https://help.marine.copernicus.eu/en/articles/7972861-copernicus-marine-toolbox-cli-subset), where more thorough documentation on this process can be also found.
````
{
    "dataset_id": "cmems_mod_ibi_phy-ssh_my_0.027deg_PT1H-m",
    "minimum_longitude": -8.0,
    "maximum_longitude": -4.0,
    "minimum_latitude": 34.0,
    "maximum_latitude": 37.5,
    "start_datetime": "2018-10-01",
    "end_datetime": "2018-11-02",
    "variables": ["zos"],
    "output_directory": "INPUT",
    "output_filename": "ibi_ssh.nc"
}
````
Be careful to set your ````end_datetime```` to be a day after the simulation end date in order not to cut off the last day.
Indeed here, in order to have the entirety of October and the first day of November, we set it at November the 2nd.
A ready copy of this file is available in the ````TOOLS```` subfolder of the ````testcases/examples/storm_surge_med```` materials.

Once saved, run
````
copernicusmarine subset --request-file request.json
````
To get the data.

Then we need wind and atmospheric pressure data; those are sourced by the European Center for Medium-range Weather Forecast's [ERA5 climate data reanalysis](https://cds.climate.copernicus.eu/datasets/reanalysis-era5-single-levels?tab=overview). 

In the [Download](https://cds.climate.copernicus.eu/datasets/reanalysis-era5-single-levels?tab=download#variable) section we select: 
````Reanalysis````; ```` 10m u-component of wind````, ````10m v-component of wind````, and ````mean sea level pressure````; 
````2018````, ````october````, all ````days```` and all ````times````; ````november 1```` and ````november 2```` must also be downloaded with the same parameters.
In ````Sub-region extraction````, we punch in our coordinates: ````North 47.34 / West -10.25 / South 28.75 / East 40.39````
Finally, we select ````NetCDF```` for our output.
After submitting our form, we can download our file from the ````My Requests```` section.
For a smoother simulation, a simple Python script named ````download_era5.py```` is provided in the TOOLS subfolder to download all the files in one go.
For said script, you are going to need ````cdo```` installed.

We now have the ````.nc```` files for wind, pressure and sea level height. 
Before proceeding, let us launch a quick ````./nc2fem -info era5_wind_201810.nc````.
From there, the terminal informs us that the coordinates are actually reversed: this is due to ECMWF's forcing system, and has to be fixed before proceeding. 
With the NCO (NetCDF Operators) suite, this is easy.
````
sudo apt install nco
ncpdq -a "-latitude" era5_wind_201810.nc era5_wind_201810_inv.nc
````
Checking our new file with ````-info```` again, nc2fem should report the successful completion of the routine.

The resulting ````.nc```` NetCDF file isn't natively supported by SHYFEM, so we need to convert it in the correct ````.fem```` format.
SHYFEM's built in tool, ````nc2fem````. 
Let's start with the ERA5 data. Run the following:
````
./nc2fem -unform -vars u10,v10,msl -descrp wind,wind,airp era5_wind_201810_inv.nc
mv out.fem INPUT/wind_201810_conv.fem
````
What this command does is simple: starting from the input ````.nc```` file, with ````-vars```` the program reads the ````u10, v10, msl```` variables and tags them (````-descrp````) with notations recognizable by SHYFEM: ````wind,wind,airp````. 
````mv out```` is just a ordinary rename procedure, as by default the program outputs standard, non-descriptive filenames such as ````out.fem````.

We do the same for our IBI data: the IBI file stores the sea level height ````-zos```` variable, so we convert it into the SHYFEM-friendly ````zeta````:
````
./nc2fem -unform -vars zos -descrp zeta INPUT/ibi_ssh.nc
mv out.fem INPUT/bc_ibi_ssh.fem
````
If the command doesn't resolve and instead asks for a NetCDF-3 filetype, run the following command to convert the IBI to NetCDF-3:
````
ncks -3 INPUT/ibi_ssh.nc INPUT/ibi_ssh_nc3.nc
````
note: ````ncks```` is part of the ````nco```` package, and as such should already be installed from before.
Done that, run the above command again with the corrected file:
````
./nc2fem -unform -vars zos -descrp zeta INPUT/ibi_ssh_nc3.nc ; mv out.fem INPUT/bc_ibi_ssh.fem
````
To check if the ````.fem```` files are complete with all the variables, you can run a quick check with the ````femelab```` tool, readily available in the SHYFEM toolbox. To run this validation on, for instance, the ERA5 file, run the following command after linking ````femelab```` with ````ln -s```` as previously shown for the other tools.
````
./femelab -info INPUT/wind_201810_conv.fem
````
Lastly, we run this command to smooth out inconsistencies between the land areas of the IBI dataset and SHYFEM land boundaries by performing extrapolations over the land pixels that fall within the SHYFEM domain.
````
./femelab -out -regexpand 0 INPUT/bc_ibi_ssh.fem
mv out.fem INPUT/bc_ibi_ssh_exp.fem
````
We also run it on the wind file to avoid unintentional pressure gradients from land bodies.
````
./femelab -out -regexpand 0 INPUT/wind_201810_conv.fem
mv out.fem INPUT/wind_201810.fem
````

# The Configuration File 

As seen in the previous cases, we have to setup our ````.str```` configuration file correctly.
Please note that not all values will be explained in this section, as we chose to focus on those that are introduced for the first time specifics to tide-surge simulations.
A readily made ````forecast_med_201810.str```` can be found in the ````testcases/examples/storm_surge_med```` folder in this repository.

## The Title Section
In this brief yet necessary introductory section, we set a longer filename that describes the simulation and a shortened one, that will be the output's.
We set the grid's path as well:
````
$title
       Mediterranean Simulation
       forecast_med_201810
       GRID/meditot_geo.grd
$end
````

## The Parameters Section
This section handles all the simulation parameters.
````
$para
       date = 20180101

       itanf = '2018-10-01::00:00'
       itend = '2018-11-01::23:00'
       idt = '300s'

       itmext = '2018-10-01::00:00'    idtext =  '15m'
       itmout=  '2018-10-01::00:00'    idtout =  '1h'
````
Nothing new here, just the times for the simulation we set before.
````
       ireib =  2	czdef = 30
````
Here we make one important change:
We set ````ireib = 2````. This parameter is relative to the bottom friction model, for which we choose a Strickler (or Manning) friction. The Strickler coefficient (that may also be remembered as the reciprocal of Manning) is ````czdef````.

````
       rtide  = 1	ltidec = 6.5e-05
````
Of particular interest here is ````rtide = 1````, that enables the forcing of the water free surface from gravity-based equilibrium tidal potential, the gravitational potential exerted by celestial bodies on Earth.
````ltidec = 6.5e-0.5```` is a calibration factor for the loading tide, the load acting on Earth's crust from the water shifting from tidal effects.

````
       href = -0.3
$end
````
Also, be aware of ````href = -0.3````: since the boundary condition at the Strait of Gibraltar follows a different, geoid-based measure for the reference depth, we have to align our reference system by compensating the difference.

## The Boundary Nodes Section
This section defines the boundary nodes and their type (open or level). 
````kbound```` is an array containing the node numbers that are part of the open boundary ordered in an anticlockwise manner. The type of boundary depends on ````ibtyp````'s number. ````ibtyp=1```` equals to an open boundary, where the water
level is imposed and the prescribed values are interpreted as water levels in meters. ````boundn```` is your input file containing the boundary data.
````
$bound1       -----ATLANTIC OCEAN------
       kbound = 8453 8457 8459 8462
       ibtyp  = 1
       boundn = 'INPUT/bc_ibi_ssh_exp.fem'
$end
````

## The Extra Section
In this section, we can get point time-series outputs in specific locations by setting the corresponding nodes in the grid.
Here, we chose 4 tide gauges: Trieste, Venezia, Ravenna and Ancona. For Venezia's case, CNR-ISMAR's 'Acqua Alta' Oceanographic Platform was chosen.
Informations on other the individual gauges, including their locations, can be found on ISPRA's [dedicated portal](https://www.mareografico.it/).
Since in this case the number of gauges is limited, the related nodes can be noted down manually with ease by using the interactive grid from before: ````./grid GRID/meditot_geo.grd````.
Finally, we pair the names to the coordinates with the ````[node][name]```` notation.
````
$extra
        4673 '1_Trieste'
        2075 '2_Venezia'
        5353 '3_Ravenna'
        5572 '4_Ancona'
$end
````
## The Name Section
In this section, the user can define the names of the input data, namely the fem file containing wind and atmospheric pressure data.
````
$name
       wind='INPUT/wind_201810.fem'
$end
````

# Running the Model

We now get into the actual running of the model. 
Run the following:
````
mpirun -np N ./shyfem forecast_med_201810.str 
````
with N as an appropriate, arbitrary number of physical processors to allot. 
We suggest N as your number of available cores (check with ````nproc````) minus 2, in order to avoid choking the machine's performance too much.

The run should take a few minutes. The process ends outputting three files.
````forecast_med_201810.ext````, for the time series at our gauges;````forecast_med_201810.hydro.shy````, the 2d fields (velocities e water levels) over the whole mesh; and a info log file ````forecast_med_201810.inf````.

For this test case the ````.ext```` file is the primary result: it contains the water level at the four tide gauge nodes every 15 minutes.

# Postprocessing

It's recommended to move the freshly made files in a clean, separate directory.
````
mkdir -p sims/all

mv forecast_med_201810.ext forecast_med_201810.inf \
   forecast_med_201810.hydro.shy  sims/all/
````
We ````split```` the ````ext```` file with ````shyelab````:
````
cd sims/all
../../shyelab -split forecast_med_201810.ext 
````
The splitting should output many files, one per variable at the four different gauges: e.g. \
````speed.2d.X````, ````velx.2d.X````,  ````vely.2d.X````, ````zeta.2d.X````,````dir.2d.X```` and ````all.2d.X````\
with ````X```` the gauge number, with ````speed```` the magnitude of the velocity vector, ````velx```` and ````vely```` the velocity components along the respective axes, ````zeta```` the water level, ````dir```` the direction and ````all```` as a compilation of all five in a single file.\
Run the given ````plot_zeta.py```` and open the output ````zeta_all.png```` for a quick visual sanity check of the results.\
````plot_zeta.py````'s results are truncated by adding ````--skip n```` to the command, with N an arbitrary number of days to be skipped. Default value is 5. We recommend ````n=15````, in order to skip the inital spin-up phase.

![zeta_all](https://github.com/giunzione/shyfemcm-ismar/blob/main/testcases/examples/storm_surge_med/plot_examples/zeta_all.png)

The animation below shows the concrete impact of the Vaia storm on water level. The gauges are marked in green.
The effect of the Kelvin waves, the amplification of waves near boundaries, is evident from the anticlockwise spinning of the water level on the upper Adriatic.

![animation_surge](https://github.com/giunzione/shyfemcm-ismar/blob/main/testcases/examples/storm_surge_med/plot_examples/animation_surge-gif.gif)

# Verification 

Let us check the quality of our results by comparing our simulated Venice gauge's water level with the CNR-ISMAR Acqua Alta Oceanographic Tower's recorded data. To compare SHYFEM water level against the recorder water level, we calculate the arithmetic mean of each of the two time series. Then, we subtract the simulation average to the observed average to calculate the offset. This offset is then subtracted from the observed data with the following results:
````
points           : 408
period           : 2018-10-16 00:00  ->  2018-11-01 23:00
sampling step    : 1.00 h
----------------------------------------------------------------
datum offset     :  +0.6087 m
  source         : column obs_corr (applied upstream by align_series.py)
  header value   :  +0.6087 m
----------------------------------------------------------------
RMSE             :   0.1017 m
MAE              :   0.0800 m
correlation r    :   0.9450
----------------------------------------------------------------
simulated peak   :  +0.843 m  on 29 Oct 13:00
observed peak    :  +0.821 m  on 29 Oct 13:00
amplitude error  :  +0.021 m  (+2% of observed amplitude)
peak lag         :   +0.00 h   (positive = model late)
                   resolved to within the 1.00 h sampling step
````
![comparison.png](https://github.com/giunzione/shyfemcm-ismar/blob/main/testcases/examples/storm_surge_med/plot_examples/comparison.png)

We can see that the simulated peak correctly falls on the very same date and time we just identified as the peak of the observed data. The difference between the simulated and observed peak level is also fairly low.

For a model that can resolve such a grid in a handful of minutes, the simulated data's accuracy is remarkable, being a few centimeters off the actual data.

Neither the Acqua Alta data nor the aforementioned scripts are provided. Further case-by-case validation is left to the end-user.