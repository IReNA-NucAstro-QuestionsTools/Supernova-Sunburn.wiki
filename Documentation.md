We based our work off of preset parameter file Example_CCSN_wind_bliss.par in WinNet, we added neutrino interactions, as seen in the Example_MRSN_nup_process_obergaulinger.par file. We then altered the Ye from 0.2 to 0.9 to see effect on nucleosynthesis and the abundance pattern.

# Resources

The edited parameter file can be found in the github repository : 

            git clone https://github.com/IReNA-NucAstro-QuestionsTools/Supernova-Sunburn.git


Requirements
- install [WinNet](https://nuc-astro.github.io/WinNet/index.html) version from 2025
 
Dependencies
- Linux, WSL for windows, or Docker for Mac
- Python 3.10 or newer

# How to run
1. Edit lines 87-97 in the par files to match your directory for the reaction data files.
2. Change line 114 Enuebar to match the value corresponding to the Ye value in the trajectory file. The correct Enuebar value can be found by running Ecalc.py
3. In main WinNet directory run  python3 makerun.py -p Working_CCSN_wind_bliss.par -r 'name for output dir'
4. In /WinNet/bin/movie_script run  python3 winnet_movie.py -i ../../'name for output dir'/ --save --output='name for movie.mp4' --interval=60

#  Physical Model
Core Collapse SuperNova

Includes:
- REACLIB-based rates
- Reverse rates and NSE fallback
- Weak interactions
- neutrino interactions
EOF
# Preset CCSN Parameters, Ye = 0.498


https://github.com/user-attachments/assets/9e94758d-c848-4ffc-b031-a5f011b33f23

# Details on the enviroment

<img width="448" height="448" alt="EnviromentInfo" src="https://github.com/user-attachments/assets/78bda076-8e10-48b5-a875-a60c1dcf84a3" />

Above are plots discribing the enviroment through the forst 3000 seconds.

<img width="602" height="395" alt="Abundance41" src="https://github.com/user-attachments/assets/975735a0-2f81-4abf-8484-58f678461a96" />

The Abundance given the present Ye = 0.41 and only using charged particle interactions.
<img width="656" height="385" alt="Ye41" src="https://github.com/user-attachments/assets/23d86548-5186-4846-9e0b-ab85358a8fe2" />

The Ye Shifts up back towards 0.5 as time evolves.


## Ye of 0.6

https://github.com/user-attachments/assets/d307d2f1-1eab-4e65-b2dc-d8c4defaff34
## Ye of 0.4

https://github.com/user-attachments/assets/0f0a5ae7-55d7-4e34-8bc5-31e79464ec85
