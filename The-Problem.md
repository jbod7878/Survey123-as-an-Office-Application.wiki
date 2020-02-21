The existing permitting and inspection workflow at the township of Hampton:

•	The permit clerk’s workflow:

o	Create a building permit represented as a point in the ArcGIS Web Application

o	Then create a second, sperate spatially overlapping point for every inspection (Figure 1)

o	Lastly, update the status of each individual permit within the application spatial database, usually at the end of the month following the inspector’s contribution

•	Inspectors contribution:

o	Perform appropriate inspection building inspections in the field

o	Record their inspections manually using paper forms

o	Lastly, give the permitting clerk all completed paper building inspection forms, usually once a month, at the end of the month.

Another important drawback of the workflow was that the 3rd party vendor had set things up using out of the box solutions and had not tailored the ArcGIS Web Application to the township needs. This led to many empty and unused fields in the supporting spatial geodatabase.

As one can tell, this was a cumbersome and antiquated workflow. Not only were there individual points needed created, but the permit information for each point also needed to be updated. Points representing the same permit were duplicated and overlapped on the web map, thus the clerk had to click on every point in order to find the appropriate point to update. Some building permits can have upwards of 30 different inspections required, spatially overlapping one another on the map. The other major drawback to this system was the timeliness. Because the township was on ArcGIS online, the building permits had the potential to be updated in real-time. However, with the inspectors not giving the reports until the end of the month, this ability is negated. Occupancy permits are reliant on the completion of inspections were held up due to this issue.

In order to create a solution, I worked with the permitting clerk and inspectors. A wish-list was compiled of what they would like to see/be able to do. The highlights of that list include:

•	* Single point on the web map and single record in the spatial database for each inspection

* •	Eliminate duplication of effort in record keeping, such as typing in the same information over and over i.e. address name, permit number, parcel number in multiple attribute tables

* •	Real-time updates to inspections logged into the web application

* •	Ease of use (no advanced GIS skill needed to maintain and advance the building permitting data entry updates going forward)
* * * * 1. * * * 
While these steps seem few, accomplishing these tasks was challenging. In order to meet these requirements, I determined that an innovative integration of Esri’s Survey123 and WebAppBuilder (WAB) would be the best course of action. 
