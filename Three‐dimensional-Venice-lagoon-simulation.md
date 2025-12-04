The Venice lagoon is characterized by a complex system of shallow areas subjected to wet-dry processes (the average basin depth is of the order of 1 m) and deeper channels (maximum depth around 15 m). We simulate a summer period when the strong diurnal heating sums up to river runoff and make the lagoon less dense than the sea-water entering from the inlets. The flow is mainly driven by the tidal currents that transport water masses with different densities along the lagoon channels. The deeper channels can experience surface stratification during summer. In this test, the lagoon is forced with analytical functions representative of a calm summer period characterized by strong solar radiation. At the inlets, the lagoon is forced with a semi-diurnal tidal signal, sea-water at 25 C and 35 PSU. The lagoon is initialized with constant temperature and salinity of 25 C and 30 PSU in order to roughly take into account the effect of rivers freshwater. The simulation lasts two days, which are not enough to establish a periodic regime especially for the salinity that is slowly transported from the inlet into the lagoon. Still, at the end of the second day, we can see the main physical processeses ongoing. A very coarse horizontal grid made out of 7842 triangular elements and 4359 nodes is used. This grid is capable of representing the main channels and islands where smaller elements are placed. 

We will see how to create a minimal simulation for this limited-area model. We will use the full multi-layer shallow water model although with simple physics and with idealized forcing conditions. We then run the test and see how to postprocess and plot the results.

## Compilation options

For this test, no specific library is needed for the compilation. Thanks to its semi-implicit timestepping, SHYFEM is quite fast for such a coarse resolution so we do not need MPI to speed up the simulation. The standard options in the ````Rules.make```` file are just fine. We will use the GOTM library, so assure that ````GOTM = true````. Although not strictly necessary, we will also show how to transform the output file to the netcdf format. In this case you need the NETCDF library installed somewhere in your system. In the ````Rules.make```` file, set ````NETCDF = true````. Normally this is enough since the place where the netcdf files reside can be found automatically. However, if the libraries are in some non standard place the directory where the NETCDF files reside (include and libraries) must also be  indicated. You can normally find the directory by one of the following commands:
````
ldconfig -p | grep libnetcdff
whereis libnetcdff
locate libnetcdff
````
Append the result to ````NETCDFDIR```` in the ````Rules.make```` file. Then compile SHYFEM.

## Test directory and data

Once you have compiled SHYFEM, we create a separate folder that will contain the test-case. This folder can be anywhere. We create a few subdirectories to better organize the files. A test directory is created and then two subdirectories to store the grid files and the input data. The test-cases that are available when you download SHYFEM in ````testcases/examples```` are already organized with such a tree. We just copy the correct test folder:
````
cp -r testcases/examples/venice_lagoon my/path/for/the/tests
cd my/path/for/the/tests/venice_lagoon
````
In this first tutorial we do not learn how to create the mesh and the input data. This is left to further tutorials. Instead both the grid and the data files are provided in the ````GRID```` and ````INPUT```` directories. We can concentrate only on the simulation settings and the postprocessing. Please check that the grid file and all input data files have been copied. You should see also the configuration files:
````venlag.str```` that tune the simulation and ````apn_venice_lagoon.str```` that tune the postpocessing. 
Concerning the executable, either you have the SHYFEM executable commands already available from anywhere in your system or you can do a symbolic link to them. The mandatory executables that we need respectively to preprocess, run, postprocess and plot the results are the following:
````
ln -s /path/to/shyfem/fembin/shypre shypre
ln -s /path/to/shyfem/fembin/shyfem shyfem
ln -s /path/to/shyfem/fembin/shyelab shyelab
ln -s /path/to/shyfem/fembin/shyplot shyplot
````
We could also use the grid command:
````
ln -s /path/to/shyfem/fembin/grid grid
````
to visualize the mesh with the associated bathymetry:
````
grid -fc7 GRID/venlag62.grd
````
By clicking on each element you can read the bathymetry value. Although the resolution is quite coarse, we can appreciate that the unstructured triangular grid is capable of representing the main channels of the lagoon that mainly affect the tidal dynamics. Eventually you can nicely plot the grid for your reports with the command:
````
shyplot GRID/venlag62.grd 
````
A pdf file namend ````plot.ps```` will be created. You can open it with the Document Viewer, Ghostscript or Okular, namely by typing one of the following commands:
````
open plot.ps
gs plot.ps
okular plot.ps
````

![Screenshot from 2024-06-24 10-45-40](https://github.com/lucarpaia/shyfemcm-ismar/assets/39189053/19fbd454-df79-488b-b952-2a12847b0e73)

Next a pre-processing routine named shypre is used to generate the bas unformatted file from the grd formatted file. You can use it with the command:
````
shypre GRID/venlag62.grd
````
The main task of this routine is the optimization of the internal numbering of the nodes and elements.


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
An adaptive timestep is selected with ````itsplt=2````, which computes a variable timestep that is optimal for stability. In SHYFEM, both the horizontal viscous and non-linear advective terms are handled explicitly and may introduce computational instabilities. Thus the timestep will adjust based on the horizontal viscous and advective Courant number, called here $CFL$. For finite difference methods such a Courant condition reads: 

$\Delta t\le\frac{CFL}{\frac{|\boldsymbol{u}|}{\Delta x}+\frac{2\nu}{\Delta x^2}}$

with $\Delta t$ the timestep, $\Delta x$ the horizontal resolution, $\boldsymbol{u}$ the current velocity, $\nu$ the horizonatal viscosity. For finite elements, due to the triangular grid, this expression is slightly more complicated. The Courant number has to be taken safely less then 1:
````
        itsplt = 2              coumax = 0.9           idtsyn = '15m'
````
We specify as well the timestep range within reasonable maximal (````idt````) and minimal (````idtmin````) values. The maximum timestep is fixed to one minute. The minimal value is kept very small in order to act as a smooth exit in case of a simulation blow up. In this case, if the computed timestep is lower then 0.1s (for such resolution, it corresponds to a current with velocity of hundreds of m/s) the simulation will exit smoothly with an error message instead of exiting with other errors more difficult to track.
````
        idt    = '1m'           idtmin = 0.1
````
Next we move to the outputs frequency. Since the output files may become very large, we can start to write them after a certain date and with a certain frequency prescribed by the user. Please note that the suffix ````out```` refers to hydrodynamics output file, ````ext```` refers to the pointwise gauge stations, and ````con```` refers to tracer output file:
````
        itmout = '2014-01-01'   idtout = '1h'
        itmext = '2014-01-01'   idtext = '5m'
        itmcon = '2014-01-01'   idtcon = '1h'
````
We move to the model, with a series of parameters that activate/deactivate certains term in the shallow water model. This can be useful in idealized studies but not here since we want to run the full model. So we set no linearizations in the mass equation and we include non-linear advection in the momentum equation as well. Density gradients between different water masses may be important in the lagoon. We thus include also the so-called "internal pressure gradient" term into the model by setting  ````ibarcl=1````. The density is computed from both salinity and temperature that are included into the model with ````itemp=1```` and ````isalt=1````. We activate also horizontal diffusivity for salinity and temperature with the horizontal diffusion parameter ````shpar```` and ````thpar````. The horizontal diffusivity is set to 0.1.
````
        iclin  = 0	ilin   = 0
        ibarcl = 1
        isalt  = 1      shpar = 0.1
        itemp  = 1      thpar = 0.1
````
We take care of adding the ````nadist```` parameter that tells SHYFEM to not compute the non-linear terms in the momentum equation close to the open boundaries because instabilities may occur. Here in the first three elements next to the lagoon inlet we consider the linearized equations.
````
        nadist = 3
````
Next come the physics. The parametrizations for the bottom and surface momentum forcing are first selected. ````ireib```` specifies the bottom friction formulation (2 correspond the Manning/Strickler formula with ````czdef```` the Strickler number). Note that other bottom friction formulations are more appropriate for a three-dimensional model. The next line is for the surface wind stress formulation. With ````iwtype````, the standard bulk formula is used with drag coefficient set by ````dragco````. Since we have included also the temperature, the parametrization for the surface heat fluxes must be fixed, we select the COARE3 formula with ````iheat=6````. The atmospheric state (wind speed, air temperature, etc...) must be given in order to compute the bulk formulas. This is done in a separate text file but this is left to a forcing data section that we will see later. We can also add surface mass-flux (evaporation/precipitation). In this case no rain file will be given so precipitation is not included. The vertical viscosity/diffusivity are computed with the well-known GOTM turbulence model (````iturb  = 1````), which is the state of the art available in SHYFEM. The GOTM scheme need a configuration file which is also given in the data section.
````
        ireib  = 2      czdef  = 36
        iwtype = 3      dragco = 2.5e-3

        iheat  = 6      hdecay = 2      botabs = 0

        ievap  = 1

        iturb  = 1
````
We move to the initial conditions. For our small semi-enclosed basin forced at the boundaries, the sea state will rapidly forget the initial state. Therefore the initial conditions, for a long-term integration will not play a crucial role. We initialized the water level and the current with a "lake at rest" state (constant water level and zero velocities). Nothing needs to be specified for the lake at rest. The tracers are initialized with constant values 
````
        salref = 30     temref = 25    
````
#### Advanced numerical parameters

We complete the para section with the numerics. For a quick start you can skip this section. Simply take out the parameters defined below and the code will use automatically the default ones. However you may already know that the numerical timestepping options are crucial for stability. It would be desirable to have a finer control on the weights of the semi-implicit scheme (the theta parameters in the standard theta-method for solving ODEs). The weights for the transport term in the continuity equation is ````azpar```` and the one for the pressure term in the momentum equations is ````ampar````. A zero weight value means explicit scheme (discouraged for stability), a value of one means an implicit scheme (discouraged for accuracy). The default value is 1/2 for both, here we take a single value for both, as in the original reference (Casulli and Cattani: Stability, accuracy and efficiency of a semi-implicit method for three-dimensional shallow water flow, Comput. Math. Appl, 1992) slightly larger then 1/2, privileging stability. There are other two terms that may be "stiff" in a coastal simulation and they are the vertical advection and vertical viscosity/diffusivity. We discretize implicitly the latter with ````atpar = 1.0```` (viscosity) and  ````adpar = 1.0```` (diffusivity). Regarding vertical advection, right now vertical advection of momentum is only handled explicit. We choose to discretize also the vertical advection of the tracers in an explicit fashion setting ````aapar = 0.0````:
````
        ampar  = 0.60   azpar  = 0.60
        atpar  = 1.0    adpar  = 1.0
        aapar  = 0.
````
In the momentum equation, first-order upwind schemes for the horizontal advection (````itlin = 0````) and vertical advection (````ihwadv = 1````) are the only choices available.
````
        itlin = 0       ihwadv = 1
````
For the tracers, we select an upwind scheme in the horizontal (````itvd   = 0````) and a second-order TVD schemes in the vertical (````itvdv   = 1````).
````
        itvd   = 0      itvdv  = 1
````
Finally we go the vertical layers discretization: ````nzadapt````  set a standard z-layer formulation. With z-layers we must pay attention to have always a first layer sufficiently thick to mantain a with positive thickness all along the simulation. With z-layer the bottom is poorly represented with a staircase approximation. With ````ilytyp=3```` SHYFEM uses the so-called "partial steps" representation. Basically, if the last layer thickness is smaller than ````
hlvmin```` of the full z-layer, it is recognized as too small and it will add the last layer to the layer
above.
````
        ilytyp = 3      hlvmin = 0.5
        nzadapt = 0
&end
````

### The section ````levels````

The next section is the level one. Here we specify the z-vertical grid. Most of the channels are less the 10 m deep, although there is a very deep point close to the Malamocco inlet that reach 40 m. We select a vertical resolution is of 1 m in the first 10 m, then we decrease the resolution with the depth.
````
$levels
        1 2 3 4 5 6 8 10 
        12 14 16 20 24 28 32 36 40
$end
````

### The section ````bound````

Then comes the boundary conditions section. The Venice lagoon is connected to the open sea through three inlets, from south to north: the Chioggia, Malamocco and Lido inlet.  One section for each open boundary is necessary. The first row contains the array containing the node numbers that are part of the open boundary. The tide is imposed with a sinusoidal oscillation of the water level that mimics a M2 tide with a typical amplitude occurring in the north Adriatic Sea. Salinity and temperature values are also typical of the summer period in the north Adriatic:
````
$bound1     ---- chioggia ----
        kbound = 150 173 172 151
        ampli = 0.40  period = 43200.  phase = 32400.  zref = 0.
        salt   = 35.
        temp   = 25.0
$end

$bound2    ---- malamocco ----
        kbound = 4311 4315 4314 4309
        ampli = 0.40  period = 43200.  phase = 32400.  zref = 0.
        salt   = 35.
        temp   = 25.0
$end

$bound3   ---- lido ----
        kbound = 2750 2757 2758 2751
        ampli = 0.40  period = 43200.  phase = 32400.  zref = 0.
        salt   = 35.
        temp   = 25.0
$end
````

### The section ````area````

You may want to select a different bottom friction coefficient for the different areas of the computational domain (sandy beach, grass, dense weeds etc ...). In SHYFEM this is realized thanks to a flag called "type" saved in the grd file. For our simple grid we have considered 9 areas. You can visualize such areas with the grid program, adding the T option:
````
grid -Tfc7 GRID/venlag62.grd
````
Then you have to associate to each flag present in the grd file a bottom friction coefficient (Strickler number in this tutorial) in the following section:
````
$area
        0 16.
        1 16.
        2 40.
        3 25.
        4 22.
        5 25.
        6 40.
        7 40.
        8 40.
        9 25.
$end
````

### The section ````extra````

The next section equips the simulation with several gauge stations that can record the time-series of the water height, currents, temperature and salinity. This section contains the array of the nodes where the gauge is placed. Additionally a string with the description of the node can be added. We use an ordered numbering plus the name of the location:
````
$extra
        2750   '1_Bocca_di_Porto_Lido'
        2449   '2_Punta_della_salute'
        2174   '3_Fusina'
        2032   '4_Poveglia' 
        3140   '5_Sant_Erasmo' 
        3342   '6_Treporti' 
        3971   '7_Le_Saline' 
$end
````

### The section ````name````

The last section is to set external files containing forcing data. Two files are necessary for the surface momentum/heat parametrizations. In the first line we set the wind time-series. In the second file the air-tempearture, cloud-cover, short and longwave radiation is given. The third file is a configuration file for the turbulence scheme GOTM:
````
$name
        wind   = 'INPUT/wind_lightBora.dat'
        qflux  = 'INPUT/heat_idealSummer.dat'
        gotmpa = 'INPUT/gotmturb.nml'
$end
````

## Run and plotting

You can finally run the code:
````
shyfem venlag.str
````
The run should take some minutes. Wait for the simulation end and check if the output files have been correctly written. You should have an hydrodynamics file ````venlag.hydro.shy```` that contains water levels and currents and a thermodynamics file ````venlag.ts.shy```` with the tracers.

We can quickly plot the solution with the ````shyplot```` command. Let's have a look to it:
````
shyplot -h
````
and
````
shyplot -info venlag.hydro.shy
````
the ````varid```` option specifies the variable to be plot. ````varid=1```` stands for the free-surface, ````varid=2```` for the velocity (you can check other correspondences from the above ````-info```` command). The ````layer```` option is for the layer to plot. We would like to plot sea surface fields and thus we select 1. The last file ````apn_venice_lagoon.str```` allows to fine tuning the plot (colorbar, plot area, thicks etc ...). We provide a standard one which use the rainbow colorbar for the velocity, viridis colorbar for the salinity and inferno colorbar for the temperature field.
````
shyplot -varid 2 -layer 1 venlag.hydro.shy  apn_venice_lagoon.str
````
A plot.ps file is created as shown before. You can open it and visualize the result! Similarly we can plot salinity and temperature fields. Note that if another plot.ps file is present in the folder, it will be overwritten.
````
shyplot -varid 11 -layer 1 venlag.ts.shy  apn_venice_lagoon.str
````
````
shyplot -varid 12 -layer 1 venlag.ts.shy  apn_venice_lagoon.str
````

![Screenshot from 2024-06-24 11-54-40](https://github.com/lucarpaia/shyfemcm-ismar/assets/39189053/62c8c297-ef24-4a6d-84e0-5b4f63bebbb9)

![Screenshot from 2024-06-24 11-54-19](https://github.com/lucarpaia/shyfemcm-ismar/assets/39189053/ae1e9895-58e9-4604-9bdc-a20b8566be01)


It can be useful to transform the SHYFEM output file to the NETCDF format. For now it is only supported the regular NETCDF one. You can use the ````shyelab```` command with ````-outformat nc````. SHYFEM works on an unstructured grid and an interpolation on a regular grid is mandatory at this point. The resolution of the regular output grid is set with ````-reg 200````, in this case 200 m, which is a compromise between accuracy and size of the output file. Run the following:
````
shyelab -outformat nc -reg 200 venlag.hydro.shy
````
and check that a file named ````out.nc```` is created. Similarly we can create a netcdf for the salinity:
````
shyelab -outformat nc -reg 200 venlag.ts.shy
````
Finally we show how to postprocess the gauge files. Again ````shyelab```` creates you text file with the solution recorderd at the different stations: 
````
shyelab -split venlag.ext
````
You can then visualize them with your preferred plotter. Here we show some examples realized with python:

![plotGauge_saltG2](https://github.com/lucarpaia/shyfemcm-ismar/assets/39189053/f2cb32c9-d6d5-4d0d-8064-a703dabb6448)
