

#  Team Supernova Sunburn

            IReNA NucAstro Hackathon 2025

Authors Brendon M. Kaniecki, Sean Byrne, Ryan Amberger

The first IReNA Nuclear Asto Questions an tools Hackathon ran on beaver island Mi in 2025.
This page was created to demenstrate what, why and how we participated in this week long adventure. 
Our group worked with WinNet which is a single zone nuclear reaction network.

[WinNet Documentation](https://nuc-astro.github.io/WinNet/)

Based of preset paramenter file, CCSN_explosive_burning_paramenters in WinNet, we added neutrino interactions, as seen in the MRSN neup parameter file. We then altered the Ye from 0.4 to 0.6 to see effect on nucleosynthesis and the abundance pattern.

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
Edit lines 99-100 to match your directory for the reaction data files.
python3 winnet_movie.py --interval=100  -i ../../runs/Working_CCSN_explosive_burning_parametrized_neup_on2/


#  Physical Model
Core Collapse SuperNova

Includes:
- REACLIB-based rates
- Reverse rates and NSE fallback
- Weak interactions
- neutrino interactions
EOF
## Preset CCSN Parameters, Ye = 0.498


https://github.com/user-attachments/assets/9e94758d-c848-4ffc-b031-a5f011b33f23



## Ye of 0.6

https://github.com/user-attachments/assets/d307d2f1-1eab-4e65-b2dc-d8c4defaff34
## Ye of 0.4

https://github.com/user-attachments/assets/0f0a5ae7-55d7-4e34-8bc5-31e79464ec85


#Relevant Publications
Citation Alexander Friedland et al JCAP02(2025)005
DOI 10.1088/1475-7516/2025/02/005