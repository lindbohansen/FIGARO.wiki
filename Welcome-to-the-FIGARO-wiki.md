# The FIGARO dosimetry framework

The FIGARO dosimetry framework consists of working guidelines and computer software for characterization of absorbed dose rates and accumulated doses to setups or organisms exposed to the field from the FIGARO Cobalt-60 source.

The framework is developed to ensure that gamma exposures at FIGARO are well characterized and that results from exposures are correctly interpreted in terms of absorbed dose rates and accumulated doses. One of the main aims of the framework is to ensure that sufficient information is available so that exposures can be reproduced later or at other facilities.

The software of the framework includes a Geant4 application for Monte Carlo radiation transport simulations and tools for dose planning, recording and reporting. The working guidelines are prepared for expert users who provide simulated, calculated or estimated absorbed dose rates and for regular users who conduct exposure experiments and are responsible for record keeping. 

You can read more about Cobalt-60 [here](http://www.nucleide.org/DDEP_WG/Nuclides/Co-60_tables.pdf), about definintions of quantities and units for ionizing radiation [here](https://watermark.silverchair.com/ndr012.pdf?token=AQECAHi208BE49Ooan9kkhW_Ercy7Dm3ZL_9Cf3qfKAc485ysgAAAbQwggGwBgkqhkiG9w0BBwagggGhMIIBnQIBADCCAZYGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMK7pN31uTUD5YcHywAgEQgIIBZzkviHxS3DIoM1ViwfuZqkie3eY76tpJekhtgsXakmBQt4GnxmaxeYTnTbxLIWtCAjRxcZF0aDuV_oF_bnR4n3CSvM3WfQsChCj9bREcVdsO7KqncMTA2T9fdWiw_3IFJfKBjdQOx-YJ_3ztokuULbPIUtCJnB8efidrgcpue2-kk5JzvjzyhSVY8oPg6NSdKsWWUwjUGIl-cYHC1F47PWcmIz1hYrto8NvmqDOnyYsbYF3jjQeX8P0FYpwI8VhT0i5r8TOKhuoUbLnMLlBP4JFFT6PfjXSxqBPBsX4HmHv3dN3KelzRsVGZTp0LPyJ4Mnufk30klUTZCzyhGihofbQAP6Fh_oP38X2nRQHUOC8-nDK99u0UBZbNSORrrkplRNjdFwkVWleIMVhNasMIIxQEEXEAz2Uy3TY8Lee5vSCXqR1hDtCODdprvQj2AN2AAaDYgJnNJZW0hGFkSK-Rc7bckIi9RRJs), and about uncertainty [here](https://www.bipm.org/utils/common/documents/jcgm/JCGM_100_2008_E.pdf).

# The FIGARO dosimetry workflow

Below you can see the dosimetry workflow for a typical exposure experiment. Available exposure time windows, target absorbed dose rates and doses, setup sizes and compositions and the required number of replicates at each dose level, all interact during planning of an exposure experiment, to result in a set of planned positions of setups and of planned exposure start and stop dates. An exposure can be split into subexposures, or so called rotations. Each rotation has its own set of planned positions of setups and its own start and stop dates.

During the second stage, an exposure experiment is setup in the FIGARO exposure hall according to the experiment plan. Air kerma rates are measured at these locations to verify the positioning. The exposures are subsequently conducted by regular users, who are responsible for recording each time the beam is opened and shut down. Concurrently, or already during planning, expert users work to determine absored dose rates, to either whole setups or to parts of a setup, at all positions of all setups in the field, at a chosen reference date. Expert users can resort to different methods; they can use actual measurements of absorbed doses, they can do calculations and use lookup tables, or they can do simulations. 

The output from the different stages of planning and conducting an exposure experiment is logged in .csv files. A markdown program reads these files and generates a dose report for the exposure experiment. 

You can run the markdown program through RStudio, which can be downloaded [here](https://www.rstudio.com/), or through an alternative platform of you choice that supports R and markdown.

![FIGARO dosimetry flowchart](https://github.com/lindbohansen/FIGARO/blob/master/framework_flowchart.png)

## The FIGARO dose report

As illustrated on the flowchart above, the markdown program that generates a dose report takes as input different .csv files. The required layout and content of these files is described below. Their layout follows the principles of tidy data. You can read more about tidy data [here](http://r4ds.had.co.nz/tidy-data.html).

### ../figaro/ssdl-2013.csv
This is a default file that should not be edited unless the FIGARO source is refilled. It contains the air kerma rates over different cross sections of the FIGARO exposure hall that were measured by the SSDL at the NPRA in 2013.

### project-info.csv
This file holds simple info that should uniquely identify an exposure experiment; a project title and a short description.

**title,description**<br>
NKS cosms, This project investigates the response of whole miniature freshwater ecoystems to four levels of dose at FIGARO.

### project-people.csv

This file lists the people that participated in an exposure experiment, along with contact details.

**name,role,email,telephone**<br>
Elisabeth Lindbo Hansen, dosimetry consultant, elisabeth.hansen@nrpa.no, 0000 000 00 000

### setup-master.csv

This file has one or more lines for each unqiue setup, listing its id and type. It lists all rotations which a setup participated in, and for each rotation, it gives a unqiue identifier for the position that the setup was located at.

**id,type,rotation,position**<br>
2,cosms,10.10.,1B

### setup-types.csv

This file contains a line for each unique type of setup used in an experiment, listing a unqiue identifier for its type, along with its width xcm in the direction going outwards from the door, its height ycm in the direction going upwards from the floor, and its length zcm in the direction going outwards from the source towards the back wall. It also list the approximate shape of the setup for use in absorbed dose calculations and the actual shape of the setup, along with a list of the main materials that the setup consisted of.

**type,xcm,ycm,zcm,approximateshape,actualshape,materials**<br>
cosms,20,20,10,box,box,water-plexiglass

### setup-rotations.csv

This file list, for each unqiuely named rotation in an exposure experiment, the set of all matched beam open (exposurestart) and beam shut (exposurestop) times, in ISO 8601 UTC format. You can read more of this format [here](https://www.iso.org/iso-8601-date-and-time-format.html) and [here](https://en.wikipedia.org/wiki/ISO_8601).

**rotation,exposurestart,exposurestop**<br>
10.10.,2016-10-11T18:41:00+02:00,2016-10-12T13:45:00+02:00

### setup-positions.csv

This file list, for each uniquely identified position in the field, the distance Xcm from the central field axis to the midpoint of the setup in the direction going outwards from the door, the distance Ycm from the floor to the lowest point on the setup, and the distance Zcm from the source focus to the front face of the setup. This distance is the distance from the front face of the setup to the outer opening of the source collimator plus 41.7 cm.

**position,Xcm,Ycm,Zcm**<br>
1B,-10.6,65,196.2

### nanodot-master.csv

This file lists the serial number of nanodots used for measurements, the type of setup that they were used to verify, a unique name for the exposure/rotation when the nanodot was exposed, a unique identifier for the position in the field it was located at, plus a unique identifier for the point were it was located (over a cross section perpendicular to the central field axis) and a unqiue identifier for the plane were it was located (along the direction of the central field axis).

**serial,type,rotation,position,point,plane**<br>
04774J,cosms,nano1,1T,center,front

### nanodot-rotations.csv

This file lists a unique identifier for each nanodot exposure window, along the set of all matched beam open (exposurestart) and beam shut (exposurestop) times belonging to this window, in ISO 8601 UTC format.

**rotation,exposurestart,exposurestop**<br>
nano1,2016-11-02T11:08:00+01:00,2016-11-02T12:08:00+01:00

### nanodot-points.csv

This file list all used combinations of setup type and nanodot point on the setup, along with the location xcm of the point relative to the midpoint of the setup in the direction going outwards from the door, and the location ycm of the point in the direction going upwards from the lowest point of the setup.

**type,point,xcm,ycm**<br>
cosms,center,0,10.3

### nanodot-planes.csv

This file list all used combinations of setup type and nanodot plane on the setup, along with the location zcm of the plane relative to the front face of the setup in the direction going outwards from the source towards the backwall.

**type,plane,zcm**<br>
cosms,front,0.6

### nanodot-readings.csv

This file lists, for each utilized combination of nanodot serial number and named rotation, the Reading of the nanoDot before the exposure, the reading after the exposure, and the quantity measured (either air kerma or absorbed dose).

**serial,rotation,preExposureReadingmGy,postExposureReadingmGy,quantity**<br>
04774J,nano1,0.185,18.906,air kerma

### absorbed-doserates-on-reference-dates.csv

This file list, for each utilized combination of setup type and position in the field, the exstimated absorbed dose rate to the setup, the relative uncertainty on the estimated absorbed dose rate, and a short description of the type of absorbed dose rate (e.g., to water for the whole setup), along with the reference date that the dose rate was calculated for.
 
**type,position,absorbedDoseRatemGyperh,relUnc,absorbedDoseRateToWhat,absorbedDoseRateRefDate**<br>
cosms,1B,32.92437025201563,0.004249685846270691,water for the whole-setup,2013-02-20T11:00:00Z

