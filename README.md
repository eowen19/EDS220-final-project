# EDS220 Final Project: Assessment of Urban Heat around LA28 Olympic Facilities
A repo to house the work for the final project of EDS220: Working with Environmental Data

# About
In the summer of 2028, Los Angeles will host the Summer Olympic Games, and already the concern around urban heat during the Games is rising. This analysis looks at average surface temperatures across Los Angeles between June and September of 2026, and compares those averages to the specific temperatures at venues slated for the Games. 

# Organisation
This repo is organised in the following manner:
    la_heat.ipynb
    README.md
    .gitignore
        data
            tl_2026_us_uac20
                tl_2026_us_uac20.cpg
                tl_2026_us_uac20.dbf
                tl_2026_us_uac20.prj
                tl_2026_us_uac20.shp
                tl_2026_us_uac20.shp.ea.iso.xml
                tl_2026_us_uac20.shp.iso.xml
                tl_2026_us_uac20.shx
            la28-facilities.csv

# Data
 The LA urban area perimeter was sourced from the U.S. Census Bureau. The urban area can be found as 'Los Angeles--Long Beach--Anaheim'. The full dataset can be accessed here: https://www.census.gov/cgi-bin/geo/shapefiles/index.php?year=2026&layergroup=Urban+Areas 
- The LA28 Facilities dataset originates from the official LA28 venue list, and is cross-referenced with Wikipedia. It can be accessed via Google Drive here: https://drive.google.com/drive/folders/1USqhiMLyN8GE05B8WJmHabviJGnmAsLP 
- The Landsat Collection 2 Level 2 Surface Temperature data is accessed via the Microsoft Planetary Computer STAC catalogue. The specific band used is lwir11. 

# References
Urban Area Perimeters: https://www.census.gov/cgi-bin/geo/shapefiles/index.php?year=2026&layergroup=Urban+Areas 
LA28 Facilities: https://drive.google.com/drive/folders/1USqhiMLyN8GE05B8WJmHabviJGnmAsLP
Landsat Collection 2 Level 2 (as landsat-c2-l2): Microsoft Planetary Computer STAC Catalogue