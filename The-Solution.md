The Solution
The first step in implementing the solution was to general outline necessary the workflow:

•	Create a building permit

•	Transition permit through phases until inspections are ready

•	Create building inspections

•	Inspectors perform inspections real time

•	Final check by permitting clerk

•	Occupancy permit issued






To create the initial building permit, I set up the smart edit widget within the WAB. The smart edit widget would pass through the address and parcel ID to the building permit being created. 






The key component to this entire workflow is the fact that the smart editor adds the spatial location of each building permit (latitude and longitude) when each building permit point is first created. While this is straightforward for a novice GIS user, for the layman this was a daunting task.  This ability to have a latitude and longitude generated at the same time as the point creation was crucial moving forward. 




After the permit point is created, the clerk cycles through the appropriate departments until the permit is ready to have inspections assigned to it. In this workflow, a button was created for the pop-up of the permit. This button opens Survey123 for desktop (note this process will only work on Windows 10 and higher). 






Using the URL schema for Survey123, all the pertinent information is passed through to the survey, thus eliminating the need to repopulate the fields and ensuring continuity from permit to inspections. The other piece of information that is passed through are the latitude and longitude. (Figure 5) These coordinates are passed directly to the geo-point question of the survey. This allows the clerk to precisely place the inspections on the same point as the permit. The survey is set up such that the clerk only needs to check the boxes for the needed inspections. This condenses all the inspections into a single point. 





Now it’s time for real time inspections. When the inspectors get a call from the job site to go out and inspect a section, they can now open their tablet up and click on the inspection. The inspector’s pop-up has a button that sends them to the web version of Survey123 and they may then edit the survey.












When the final inspection is complete, the notation on the map will change and this will inform the permitting clerk to verify that everything is done and can then close out the permit and inspection and issue the occupancy permit.
