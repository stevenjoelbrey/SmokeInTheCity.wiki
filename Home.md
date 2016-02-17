## Welcome to the SmokeInTheCity wiki!

In an effort to be as open, transparent, and reproducible as possible I am moving my analysis from a Colorado State University cluster to a public project online.  

Eventually this Wiki will contain all the code used to perform my analysis + a walkthrough of the order of which the run 
the scripts. 


Coding order to re-create this analysis using this code. 

**DownloadEPAData.R**

**createEPASpeciesArray.R**

**mergeAnnualTimeSeries.R**

**compareData.R** - has a function to compare the data I have stored and use for analysis vs. that which can be interactively plotted on the EPA's website. http://www3.epa.gov/airdata/ad_viz_plotval.html

Next get the HMS data and create the time series masks and data packets. 

**downLoadHMSSmokeData.R** - gets the HMS data stored online at ftp://satepsanone.nesdis.noaa.gov/volcano/FIRE/HMS_smoke/

Subset all the data of interest by May-September and create a packet of data to use for analysis. This requires reading in PM and smoke data and matching them all to ozone measurements. This is handled by

**readGISSmokeData.R**

