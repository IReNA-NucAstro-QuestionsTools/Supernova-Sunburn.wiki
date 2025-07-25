# Introduction

We took an exsisting simulation in WinNet based on r-process in CCSN winds[1]. We then modified the parameter file and trajectory files to vary the Ye to investigate how sensitive the abundance patternes and pathways with to the Ye value. Below is a step by step guide to how we made these calculations.

Move Working_CCSN_wind_bliss.par file to /WinNet/par/ and all Traj_CPR2_*.txt files to /WinNet/data/Example_data/Working_CCSN_wind_bliss/
Each Traj_CPR2_*.txt was altered to change the last column to the Ye desired at the start of the calculation. 

# How to run

1. Edit lines 87-97 in the Working_CCSN_wind_bliss.par files to match your directory for the reaction data files. Start with Traj_CPR2_Ye_0.20.txt.
2. Change line 114 Enuebar to match the value corresponding to the Ye value in the trajectory file. The correct Enuebar value can be found by running Ecalc.py. How this value was calculated can be found in the conclusion page of this wiki.  
3. In main WinNet directory run

       python3 makerun.py -p Working_CCSN_wind_bliss.par -r 'name for output dir'

4. In /WinNet/bin/movie_script run

       python3 winnet_movie.py -i ../../'name for output dir'/ --save --output='name for movie.mp4' --interval=60

5. Repeat steps 1-4 for each Traj_CPR2_Ye_*.txt and Enubar

6. The Plot_me_Ye_range.py can be used to see the output from these, there is some documentation in that code for how to use the plotting code.  

# Lessons Learned

The original plan was to use:

       python3 makerun.py -p Working_CCSN_explosive_burning_nup.par -r 'name for output dir'

This file was used to see the $\bar{\nu}$ p process, given there was no neutrino interaction incoperated. One day was spent altering the parameter file and exploring the nuflag settings. This taught us that the nuflag 3 or 4 utalize similar reaction rate information. After altering the parameter file to extremes , we did not see the breakthrough to higher A values that is a major attribute of the nutrino interaction in extreme enviroments. 

# NuFlag 2

<img width="446" height="248" alt="nuflag2" src="https://github.com/user-attachments/assets/0d6d443b-5f71-42a0-80aa-63b982dec830" />

# NuFlag 3

<img width="449" height="251" alt="nuflag3" src="https://github.com/user-attachments/assets/4e7e03da-4b74-4fe1-b12f-3c110cad7e3c" />

# NuFlag 4

<img width="479" height="256" alt="nuflag4" src="https://github.com/user-attachments/assets/f9cedbe7-eaae-4fdc-9475-58087bd646f3" />

NuFlag 4 had the most reactions 
