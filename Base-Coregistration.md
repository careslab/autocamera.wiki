**da Vinci base co-registration**

In the da Vinci platform the relative transformation between the bases of the arms are determined by the set up joints. But many groups do not have access to the set up joints or are not able to retrieve the joint angles for them. We have come up with a way to determine their relative transformations.

**How it works**

**Requirements**

Run the simulation of the da Vinci. We need the D-H parameters provided by the running nodes. 
$ roslaunch autocamera test_simulation.launch

We also need to run the [sawIntuitiveResearchKitQtConsoleJSON](https://github.com/jhu-dvrk/sawIntuitiveResearchKit/wiki/Examples#4-sawintuitiveresearchkitqtconsolejson). It provides us with topics that we can read joint angles from.

**The coregistrator class**
In the scripts folder we have provided the **base_coregistration.py** file. It contains the **coregistrator** class.
The key elements in the coregistrator class are:
 - collect function: This function waits for you until you have positioned the arms in such a way that the tips are touching. Then you can record their joint angles by pressing 'y'. You can end by pressing 'q'.
 - mode parameter: This parameter tells the class what two arms we are working on. There are two options, coregistrator.REGISTRATION_MODE.PSM1_ECM and coregistrator.REGISTRATION_MODE.PSM1_PSM2
 - optimize_bases: This function runs the optimization algorithm based on what mode we have chosen and the data we have collected. After the optimization is done it prints the results in the console.
 - save_to_db: This function saves all the data we have recorded to a file
 - read_from_db: This function reads the data we have written to a file back into the program. We can use this function to skip the collection part.


