

 # Team Supernova Sunburn
IReNA NucAstro Hackathon 2025

echo " Cloning wiki repo..."
rm -rf "$TMP_DIR"
git clone "$[https://github.com/IReNA-NucAstro-QuestionsTools/Supernova-Sunburn.git]" "$TMP_DIR"

cd "$TMP_DIR" || exit

echo "Creating wiki pages..."
Installation
install WinNet version from 2025
Dependencies
-Linux or WSL
-Docker for Mac
- Python 

## Build Instruction

# sage
python3 winnet_movie.py --interval=5  -i ../../runs/Working_CCSN_explosive_burning_parametrized_neup_on2/

See [Input Format](Input-Format) for more.
EOF

#  Physical Model

The network solves the abundance evolution:

\[
\\frac{dY_i}{dt} = \sum_j R_{ij}(T,\\rho) Y_j
\]

Includes:
- REACLIB-based rates
- Reverse rates and NSE fallback
- Weak interactions
-neutrino interactions
EOF

# Commit and push (in case you forgot)
echo "Committing and pushing to GitHub..."
git add .
git commit -m "Initialize CCSN Network Wiki"
git push origin main
