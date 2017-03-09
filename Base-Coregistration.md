**da Vinci base co-registration**

In the da Vinci platform the relative transformation between the bases of the arms are determined by the set up joints. But many groups do not have access to the set up joints or are not able to retrieve the joint angles for them. We have come up with a way to determine their relative transformations.

**How it works**

**Requirements**

Run the simulation of the da Vinci. We need the D-H parameters provided by the running nodes. 

$ roslaunch autocamera test_simulation.launch

We also need to run the [sawIntuitiveResearchKitQtConsoleJSON](https://github.com/jhu-dvrk/sawIntuitiveResearchKit/wiki/Examples#4-sawintuitiveresearchkitqtconsolejson). It provides us with topics that we can read joint angles from.

$ rosrun dvrk_robot dvrk_console_json -j console-full-wsu.json

**The coregistrator class**
In the scripts folder we have provided the **base_coregistration.py** file. It contains the **coregistrator** class.
The key elements in the coregistrator class are:
 - collect function: This function waits for you until you have positioned the arms in such a way that the tips are touching. Then you can record their joint angles by pressing 'y'. You can end by pressing 'q'.
 - mode parameter: This parameter tells the class what two arms we are working on. There are two options, coregistrator.REGISTRATION_MODE.PSM1_ECM and coregistrator.REGISTRATION_MODE.PSM1_PSM2
 - optimize_bases: This function runs the optimization algorithm based on what mode we have chosen and the data we have collected. After the optimization is done it prints the results in the console.
 - save_to_db: This function saves all the joint angles we have recorded to a file
 - read_from_db: This function reads the data we have written to a file back into the program. We can use this function to skip the collection part.

**The Registration**

**Collecting Joint Angles**
- In the main function, the following lines of code instantiate the coregistrator class and start the collection phase:
    c = coregistrator()
    c.collect()
- After running the simulation and the sawIntuitiveResearchKitQtConsoleJSON we can run the coregistrator
- In the collection phase use the clutches on two of the arms to move the arms freely. Arms may also be moved freely if the PID is disabled for that arm in the PID tab of the QtConsole application.
- Touch the tips of the two arms we are trying to co-register. Press 'y' in the command line to record that specific set of joint angles. Do this multiple times (about 10 is sufficient). Press 'q' when done.
- The collection phase is now over. If desired we could have included code in the main function to save the joint angles into a file at this point:
c.save_to_db("my_registration_joint_angles")

We can also skip the collection phase if we want to read from a previously recorded file:
c.read_from_db("joint_angles.db_10_19_16")

**The Optimization Phase**

After having collected the data either with the collect() function or from a saved file we can include the code to run optimization:
 - Set the optimization mode: We have two modes for the optimization. Between PSM1 and PSM2, or PSM1 and ECM. They are included in the coregistrator.REGISTRATION_MODE.
    - coregistrator.REGISTRATION_MODE.PSM1_ECM
    - coregistrator.REGISTRATION_MODE.PSM1_PSM2


c.mode = c.REGISTRATION_MODE.PSM1_ECM

c.optimize_bases()

**The Output**

After running the optimization we get the result:
Optimization terminated successfully.
         Current function value: 0.001339
         Iterations: 5450
         Function evaluations: 8496
  status: 0
    nfev: 8496
 success: True
     fun: 0.0013389134282196864
       x: array([ 0.08720668,  0.11661279, -0.01947098,  0.232782  ,  0.30812437,
        1.91010219])
 message: 'Optimization terminated successfully.'
     nit: 5450
[ 0.08720668  0.11661279 -0.01947098  0.232782    0.30812437  1.91010219]

The value in front of the 'fun:' word is the error of the optimization in meters. In this instance the error is about 1 mm.

We also get a transform from the base of the arm to the world:

psm2 relative to world: 
xyz="-0.255992210487 0.0215709463663 0.48052901577" rpy="0.232781998585 0.308124370837 1.13010219107" 

If we assign this transformation to the simulation it would match the hardware closely. We (CARESLAB) set that transformation inside the [file](https://github.com/careslab/autocamera/blob/master/model/psm_two.urdf.xacro) for each arm. 

Here is how closely our simulation matches our hardware as the result of this co-registration:
![](https://github.com/careslab/autocamera/blob/master/images/coregistration_results.jpg)

**Copyright**

Please acknowledge the [CARES lab](http://ece.eng.wayne.edu/~apandya/caresweb/) if you use this code or the autocamera code.

**REFERENCES**

ESLAMIAN, Shahab, et al. "Towards the Implementation of an Autonomous Camera Algorithm on the da Vinci Platform." Medicine Meets Virtual Reality 22: [NextMed/MMVR22 220 (2016): 118](https://books.google.com/books?hl=en&lr=&id=sLgtDAAAQBAJ&oi=fnd&pg=PA118&dq=eslamian+pandya&ots=Ej9R0hxPi4&sig=0XNc6oHI5eySjreSZpi3bg4CeaM)