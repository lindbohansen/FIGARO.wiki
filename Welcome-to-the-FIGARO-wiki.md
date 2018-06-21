# The FIGARO dosimetry workflow

Below you can see the dosimetry workflow for a typical exposure experiment. Available exposure time windows, target absorbed dose rates and doses, setup sizes and compositions and the required number of replicates at each dose level, all interact during the planning of an exposure experiment. This stage results in a set of planned positions of setups and of planned exposure start and stop dates. An exposure can be split into subexposures, or so called rotations. Each rotation has its own set of planned positions and its own start and stop dates.

During the second stage, an exposure experiment is setup in the FIGARO exposure hall according to the experiment plan. Once actual placements in the hall are determined, air kerma rates are measured at these locations to verify that the positions are correct according to the plan. The exposures are subsequently conducted by regular users, who are responsible for recording each time the beam is opened and shut down. Concurrently, or already during planning, expert users work to determine absored dose rates, to either whole setups or to parts of a setup, at all positions of all setups in the field, at a chosen reference date. Expert users can resort to different methods; they can use actual measurements of absorbed doses, they can do calculations and use lookup tables, or they can do simulations. 

The output from the different stages of planning and conducting an exposure experiment is logged in .csv files. A markdown program reads these files and generates a dose report for the exposure experiment.

![FIGARO dosimetry flowchart](https://github.com/lindbohansen/FIGARO/blob/master/framework_flowchart.png)

## The FIGARO dose report

As illustrated on the flowchart above, the markdown program that generates a dose report takes as input different .csv files. The required layout and content of these files is described below.

### ../figaro/ssdl-2013.csv

### project-info.csv

### project-people.csv

### setup-master.csv

### setup-types.csv

### setup-rotations.csv

### setup-positions.csv

### nanodot-master.csv

### nanodot-rotations.csv

### nanodot-points.csv

### nanodot-planes.csv

### nanodot-readings.csv

### absorbed-doserates-on-reference-dates.csv

