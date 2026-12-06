## Related paper and citation

If you use this repository or its experimental datasets, please cite the associated paper:

Iago Alves Pereira, Vergilio Torezan Silingardi Del Claro, Dawn M. Tilbury, and Kira Barton (2026). [A Reusable and Maintainable Digital Twin Framework for State Estimation Using Physics-Based Models of Mechanical Systems: Predictive Maintenance Case Studies](https://www.sciencedirect.com/science/article/pii/S0166361526001077#sec6). *Computers in Industry*, **181**, 104540. [doi:10.1016/j.compind.2026.104540](https://doi.org/10.1016/j.compind.2026.104540).

The experimental datasets associated with the paper are available in [this repository](https://github.com/ipereiraumich/UofM-Fault-Simulation-Testbed-for-Rotating-Equipment).

# Project description
The UofM-Fault-Simulation-Testbed-for-Rotating-Equipment consists of a platform capable of testing mechanical faults in rotating machines in different degrees of severity. The goal of this testbed is to induce faults on the rotating machine demonstrating how the severity of the mechanical failure affects the machine's behavior, simulating a degradation condition in a controlled manner. Some of the faults that can be simulated on the testbed are: unbalance, mechanical looseness at one bearing, mixed misalignment (parallel misalignment and angular misalignment), cracked shafts, and general ball-bearing faults. The fault simulator testbed is presented in [image 1](https://drive.google.com/file/d/1zxodo8c8j94KdfWyxzsHWRNNT9ywAchl/view?usp=drivesdk).

![Fault simulation testbed showing the four proximity probe locations](assets/images/testbed.webp)

*Figure 1. Fault simulation testbed and probe locations. [Full-resolution original](https://drive.google.com/file/d/1zxodo8c8j94KdfWyxzsHWRNNT9ywAchl/view?usp=drivesdk).*

## Database description
Although multiple faults can be simultaneously induced on the testbed, the database is composed of data sets with vibration signals of two distinct rotating machines ([image 2](https://drive.google.com/file/d/1NlPk2zT7DtFcQ8HruDzAr3CB-8JsyN0L/view?usp=drivesdk)) operating in several degradation conditions of unbalance and mechanical looseness. The rotating machines selected for this database are significantly different, as depicted in [image 2](https://drive.google.com/file/d/1NlPk2zT7DtFcQ8HruDzAr3CB-8JsyN0L/view?usp=drivesdk). Machine 1 has a 10 $mm$ diameter shaft 960 $mm$ long and two aluminum disks of approximately 3.4 $kg$ each, width of 18 $mm$, and outer diameter of 150 $mm$  attached to the machine shaft to increase system's inertia. On the other hand, machine 2 is composed of a 10 $mm$ diameter shaft 660 $mm$ long with one disk attached to the shaft. When both machines are compared, it can be concluded that machine 1 presents higher inertia and lower stiffness when compared to machine 2, leading to significantly different dynamic behavior, which is depicted in [image 3](https://drive.google.com/file/d/16kfsGYzHw9nsGDLdCyYJeIawLVIV8iyj/view?usp=drivesdk).

![Machine 1 with two disks and Machine 2 with one disk, showing bearing locations](assets/images/machines-1-and-2.webp)

*Figure 2. Machine 1 and Machine 2 configurations. [Full-resolution original](https://drive.google.com/file/d/1NlPk2zT7DtFcQ8HruDzAr3CB-8JsyN0L/view?usp=drivesdk).*

![Free-vibration spectra of Machines 1 and 2 after impact](assets/images/free-vibration.webp)

*Figure 3. Free-vibration response of the two machines after impact. [Full-resolution original](https://drive.google.com/file/d/16kfsGYzHw9nsGDLdCyYJeIawLVIV8iyj/view?usp=drivesdk).*

To build the database, the vibration of both machines is collected when the systems experience different unbalance or mechanical looseness levels. All data sets are composed of 4 time-series displacement signals (one from each inductive sensor) of about 30 $s$ duration recorded at a sample-frequency of 10 $kHz$. The testbed presents two IF6030 inductive analog sensors near each bearing, accurately measuring mechanical vibration in vertical and horizontal directions using National Instrument LabView and a myRIO-1900. Each data set experimentally demonstrates the machine behavior for a unique severity of one mechanical fault, originating one distinct operating condition per data set, as shown in [image 4](https://drive.google.com/file/d/1Ni4MvdWRy-HT1nbFeluoiXMe-i8WEkSA/view?usp=drivesdk). The rule of thumb is that the higher the operating condition number, the higher the severity of the fault.

![Dataset organization and vibration RMS across operating conditions](assets/images/dataset-representation.webp)

*Figure 4. Dataset organization and vibration RMS across operating conditions. [Full-resolution original](https://drive.google.com/file/d/1Ni4MvdWRy-HT1nbFeluoiXMe-i8WEkSA/view?usp=drivesdk).*

The signals are in mV and need to be converted to mm using the sensor and data acquisition system sensitivity. 
   
* myrio_sen    = 1/0.41 # [mV/mV] Data acquisition system sensitivity
* sens_prob1   = 1/3100 # [mm/mV] Prob 1 sensitivity 
* sens_prob2   = 1/3021 # [mm/mV] Prob 2 sensitivity
* sens_prob3   = 1/3100 # [mm/mV] Prob 3 sensitivity 
* sens_prob4   = 1/3100 # [mm/mV] Prob 4 sensitivity


## Individual Data set description 

All the data sets are in a .lvm format. The way the data is saved on the .lvm file is presented below:

**OBS 1:** Refer to [image 1](https://drive.google.com/file/d/1zxodo8c8j94KdfWyxzsHWRNNT9ywAchl/view?usp=drivesdk) to identify the probes on the actual system.

**OBS 2:** The file  [Converting .lvm file to dataframe](https://github.com/ipereiraumich/UofM-Fault-Simulation-Testbed-for-Rotating-Equipment/blob/main/Converting%20.lvm%20file%20to%20dataframe) shows how to extract data from a .lvm file to a Pandas dataframe.

### Machine 1 -  Unbalance - Rotating speed: **750 rpm** - Data set can be downloaded [here](https://drive.google.com/uc?export=download&id=1vVSYf-dHQLKWGUPkY29e4sbTj_WS__0V).

* prob 1 = **data[:,2]** # Extracting experimental data from the dataframe - Vertical proximity prob 1
* prob 2 = **data[:,1]** # Extracting experimental data from the dataframe - Horizontal proximity prob 2
* prob 3 = **data[:,4]** # Extracting experimental data from the dataframe - Vertical proximity prob 3
* prob 4 = **data[:,3]** # Extracting experimental data from the dataframe - Horizontal proximity prob 4

### Machine 1 -  Mechanical Looseness - Rotating speed: **750 rpm** - Data set can be downloaded [here](https://drive.google.com/uc?export=download&id=1LZe58k1kQBkhpe35ku3oeXmuvmbJMdF6).

* prob 1 = data[:,1] # Vertical proximity sensor 1
* prob 2 = data[:,2] # Horizontal proximity sensor 2
* prob 3 = data[:,3] # Vertical proximity sensor 3
* prob 4 = data[:,4] # Horizontal proximity sensor 4

### Machine 2 -  Unbalance - Rotating speed: **1000 rpm** - Data set can be downloaded [here](https://drive.google.com/uc?export=download&id=1C1k2esdPfYejSrgyzGE1hPfQ3cbJyKfz).

* prob 1 = data[:,1] # Vertical proximity sensor 1
* prob 2 = data[:,2] # Horizontal proximity sensor 2
* prob 3 = data[:,3] # Vertical proximity sensor 3
* prob 4 = data[:,4] # Horizontal proximity sensor 4

### Machine 2 -  Mechanical Looseness - Rotating speed: **1000 rpm** - Data set can be downloaded [here](https://drive.google.com/uc?export=download&id=116R3rsfCEY-nhwXUWpiZvetjQcHZoAiP).

* prob 1 = data[:,1] # Vertical proximity sensor 1
* prob 2 = data[:,2] # Horizontal proximity sensor 2
* prob 3 = data[:,3] # Vertical proximity sensor 3
* prob 4 = data[:,4] # Horizontal proximity sensor 4


