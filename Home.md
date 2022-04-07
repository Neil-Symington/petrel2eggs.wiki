Geoscience Australia is committed to it maximizing the value of its data. (Hydro)geological interpretation is a key output of many of the projects across the minerals, energy and groundwater teams. The Estimates of Geological and Geophysical Surfaces (EGGs) database was developed to store standardised interpretation of stratigraphic horizons. A WMS link to the database can be found here (https://dev.ecat.ga.gov.au/geonetwork/srv/api/records/c06d4035-d16b-4c37-a3af-fa7219c5d264). Furthermore, capturing uncertainty is critical for ensuring the data can be used appropriately. For more detail discussion on uncertainty relating to geological interpretation, see the accompanying page in the wiki.

In this package we take interpreted stratigraphic horizons from Petrel, make them eggs compliant by attaching relevant metadata, compress the data for efficiency of storage and estimate uncertainty of the interpretation using a user derived input model. Below I will briefly describe each step in the work flow though it should be transparent by reading the pertrel2eggs.py script.

1. The input data is an IESX seismic horizon file exported from Petrel. Geoscience Australia has developed a workflow for converting Airborne EM data into segy for use in powerful software used in the Petroleum industry such as Petrel. The data conversion workflow can be seen here: https://github.com/Neil-Symington/AEM2SEG-Y . Importantly, the horizon file should relate to a single interface between two known stratigraphic layers that are captured in the Australian Stratigraphic Units Database (https://asud.ga.gov.au/) and the coordinates (X,Y,Z) should relate to a known geodatum.

2. The data are imported into table using the excellent Pandas package (https://pandas.pydata.org/). The ground elevation for each point is recovered by accessing the original segy files and running a nearest neighbour search. Once the ground elevation is known we are able to calculate the interpreted depth below ground level.

3. Using the template spreadsheet ("OollooJinducking_EGGS_template.csv") we assign the metadata that is required by EGGS to each point. A limitation of this workflow is that Petrel does not allow tagging of metadata for individual or groups of points. To do this I recommend post-processing the EGGS file within a GIS software like QGIS.

4. Estimate uncertainty for each point using and uncertainty model. I recommend creating visually assessing if the choice in uncertainty model is appropriate, preferably using a probabilistic AEM inversion. This is described in detail in the AEM uncertainty page in this wiki. 

5. Compress the points using the Ramer-Douglas-Packer algorithm (https://rdp.readthedocs.io/en/latest/). Petrel automatically resamples interpreted polylines at every AEM fiducial that the polyline intersects leading to considerable redundancy. The RDP algorithm aims to reduce the size of the point data without significant destruction.

6. Export the points to csv for post processing in excel, GIS or entry straight into EGGS*.

*Note that at the time of writing this the EGGS schema was still being developed and as such the output fields exported as part of this workflow may not be directly EGGS compliant. I will do my best to update the package as the schema is set in stone and we test loading using data from this workflow.
