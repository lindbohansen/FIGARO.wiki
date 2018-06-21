# The FIGARO dosimetry workflow

Below you can see the dosimetry workflow for a typical exposure experiment. Available exposure time windows, target absorbed dose rates and doses, setup sizes and compositions and the required number of replicates at each dose level, all interact during the planning of an exposure experiment. This stage results in a set of planned positions of setups and of planned exposure start and stop dates. An exposure can be split into subexposures, or so called rotations. Each rotation has its own set of planned positions and its own start and stop dates.

During the second stage, an exposure experiment is setup in the FIGARO exposure hall according to the experiment plan. Once actual placements in the hall are determined, air kerma rates are measured at these locations to verify that the positions are correct according to the plan. The exposures are subsequently conducted by regular users, who are responsible for recording each time the beam is opened and shut down. Concurrently, or already during planning, expert users work to determine absored dose rates, to either whole setups or to parts of a setup, at all positions of all setups in the field, at a chosen reference date. Expert users can resort to different methods; they can use actual measurements of absorbed doses, they can do calculations and use lookup tables, or they can do simulations. 

The output from the different stages of planning and conducting an exposure experiment is logged in .csv files. A markdown program reads these files and generates a dose report for the exposure experiment.

![FIGARO dosimetry flowchart](https://github.com/lindbohansen/FIGARO/blob/master/framework_flowchart.png)

## The FIGARO dose report

As illustrated on the flowchart above, the markdown program that generates a dose report takes as input different .csv files. The required layout and content of these files is described below. Their layout follow the principles of tidy data. You can read more about tidy data [here](http://r4ds.had.co.nz/tidy-data.html).

### ../figaro/ssdl-2013.csv

### project-info.csv

**title,description**<br>
NKS cosms, This project investigates the response of whole miniature freshwater ecoystems to four levels of dose at FIGARO.

### project-people.csv

**name,role,email,telephone**
Elisabeth Lindbo Hansen, dosimetry consultant, elisabeth.hansen@nrpa.no, 0000 000 00 000

### setup-master.csv

**id,type,rotation,position**
2,cosms,10.10.,1B

### setup-types.csv

**type,xcm,ycm,zcm,approximateshape,actualshape,materials**
cosms,20,20,10,box,box,water-plexiglass

### setup-rotations.csv

**rotation,exposurestart,exposurestop**
10.10.,2016-10-11T18:41:00+02:00,2016-10-12T13:45:00+02:00

### setup-positions.csv

**position,Xcm,Ycm,Zcm**
1B,-10.6,65,196.2

### nanodot-master.csv

**serial,type,rotation,position,point,plane**
04774J,cosms,nano1,1T,center,front

### nanodot-rotations.csv

**rotation,exposurestart,exposurestop**
nano1,2016-11-02T11:08:00+01:00,2016-11-02T12:08:00+01:00

### nanodot-points.csv

**type,point,xcm,ycm**
cosms,center,0,10.3

### nanodot-planes.csv

**type,plane,zcm**
cosms,front,0.6

### nanodot-readings.csv

**serial,rotation,preExposureReadingmGyperh,postExposureReadingmGyperh,quantity**
04774J,nano1,0.185,18.906,air kerma rate

### absorbed-doserates-on-reference-dates.csv

**type,position,absorbedDoseRatemGyperh,relUnc,absorbedDoseRateToWhat,absorbedDoseRateRefDate**
cosms,1B,32.92437025201563,0.004249685846270691,water for the whole-setup,2013-02-20T11:00:00Z

