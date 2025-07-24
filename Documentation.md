We based our work off of preset parameter file Example_CCSN_wind_bliss.par in WinNet, we added neutrino interactions, as seen in the Example_MRSN_nup_process_obergaulinger.par file. We then altered the Ye from 0.2 to 0.9 to see effect on nucleosynthesis and the abundance pattern.

# Resources

The edited parameter file can be found in the github repository : 

git clone "$[https://github.com/IReNA-NucAstro-QuestionsTools/Supernova-Sunburn.git]"

Requirements
- install WinNet version from 2025
 

Dependencies
- Linux or WSL
- Docker for Mac
- Python 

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
## Preset CCSN Parameters, Ye = 0.498

<img width="448" height="448" alt="EnviromentInfo" src="https://github.com/user-attachments/assets/76922aa8-5b38-47dd-881f-283fbf321aab" />

https://github.com/user-attachments/assets/9e94758d-c848-4ffc-b031-a5f011b33f23



## Ye of 0.6

https://github.com/user-attachments/assets/d307d2f1-1eab-4e65-b2dc-d8c4defaff34
## Ye of 0.4

https://github.com/user-attachments/assets/0f0a5ae7-55d7-4e34-8bc5-31e79464ec85
