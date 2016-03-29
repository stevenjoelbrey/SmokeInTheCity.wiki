## Welcome to the SmokeInTheCity wiki!

In an effort to be as open, transparent, and reproducible as possible I am moving my analysis from a Colorado State University cluster to a public project online.  

This repository contains all the code used in the analysis of the ES&T publication (http://pubs.acs.org/doi/abs/10.1021/acs.est.5b05218). Make sure to see the correction (http://pubs.acs.org/doi/abs/10.1021/acs.est.6b01175).


Coding order to re-create this analysis using this code. 

**DownloadEPAData.R**

**createEPASpeciesArray.R**

**mergeAnnualTimeSeries.R**

**compareData.R** - has a function to compare the data I have stored and use for analysis vs. that which can be interactively plotted on the EPA's website. http://www3.epa.gov/airdata/ad_viz_plotval.html

Next get the HMS data and create the time series masks and data packets. 

**downLoadHMSSmokeData.R** - gets the HMS data stored online at ftp://satepsanone.nesdis.noaa.gov/volcano/FIRE/HMS_smoke/

Subset all the data of interest by May-September and create a packet of data to use for analysis. This requires reading in PM and smoke data and matching them all to ozone measurements. This is handled by

**readGISSmokeData.R**

This script creates an analysis data packet that includes ozone data, PM data, and masks indicating when a surface monitor was smoke-impacted based on arguments passed to readGISSmokeData.R

Another important function is **subsetECMWFData.R**. This data subsets the very large netcdf data downloaded from ecmwf (http://apps.ecmwf.int/datasets/data/interim-full-daily/levtype=sfc/). Details on what data needs to be downloaded, including URLs and an image of the selection made to download the file can be found in /ecmwfData. The nc file is too big to make working with it nice and friendly. **subsetECMWFData.R** takes the downloaded data, rotates the grid to be much friendlier for plotting and working with in R and returns an .RData file of the data needed for **assignECMWFDataToMonitor.R**.

**assignECMWFDataToMonitor.R** is used every time the runAnalysisPipeline.R is run and the temperature argument is == "ecmwf". A function is used to find the appropriate gridpoint's temperature data and match the time series to the measured PM and ozone data. Note, this is the script where the typo that lead to the correction was located. It has been fixed. 

**getWeatherData.R** is used every time the runAnalysisPipeline.R is run and temperature argument is == "wunderground". This function pulls the data from the nearest airport temperature station based on the maxDistance argument specified. 

## Estimating the difference in smoke-impacted and smoke-free ozone MDA8 values

**runAnalysisPipeline.R** is the script that can be run to create analysis figures based on the arguments specified in the header of the script. This script **will not work until you have the needed ecmwfData/ .RData files**. These files are too big to store in this repository. If you want these files you either need to download the netcdf data yourself and use R/subsetECMWFData.R to generate the required .RData or download them from my research website.
* [t2m.RData](http://www.atmos.colostate.edu/~sjbrey/data/smokeInTheCity/ecmwfData/t2m.RData) 
* [tcc.RData](http://www.atmos.colostate.edu/~sjbrey/data/smokeInTheCity/ecmwfData/tcc.RData)

The netCDF files I used to generate these .RData files are available. If you would like these files please contact me. 





