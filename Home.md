

 # Team Supernova Sunburn
IReNA NucAstro Hackathon 2025

echo "📁 Cloning wiki repo..."
rm -rf "$TMP_DIR"
git clone "$[https://github.com/IReNA-NucAstro-QuestionsTools/Supernova-Sunburn.git]" "$TMP_DIR"

cd "$TMP_DIR" || exit

echo "📄 Creating wiki pages..."


# Create Installation.md
cat << EOF > Installation.md
# ⚙️ Installation
install WinNet version from 2025
## Dependencies

-Linux or WSL
-Docker for Mac
- Python 

## Build Instructions

\`\`\`bash
git clone https://github.com/$REPO
cd ccsn-network
mkdir build && cd build
cmake ..
make -j4
\`\`\`
EOF

# Create Usage.md
cat << EOF > Usage.md
# Usage
python3 winnet_movie.py --interval=5  -i ../../runs/Working_CCSN_explosive_burning_parametrized_neup_on2/

See [Input Format](Input-Format) for more.
EOF

# Create Input-Format.md
cat << EOF > Input-Format.md
# 📄 Input Format

The input file uses YAML:

\`\`\`yaml
initial_abundances: path/to/abundances.xml
reaction_library: path/to/reaclib.xml
temperature_profile: path/to/temp.dat
density_profile: path/to/rho.dat
timestep: 1e-6
stop_time: 1.0
\`\`\`
EOF

# Create Physical-Model.md
cat << EOF > Physical-Model.md
# 🔬 Physical Model

The network solves the abundance evolution:

\[
\\frac{dY_i}{dt} = \sum_j R_{ij}(T,\\rho) Y_j
\]

Includes:
- REACLIB-based rates
- Reverse rates and NSE fallback
- Weak interactions
EOF

# Commit and push
echo "📤 Committing and pushing to GitHub..."
git add .
git commit -m "Initialize CCSN Network Wiki"
git push origin main

echo "✅ Wiki created at https://github.com/IReNA-NucAstro-QuestionsTools/Supernova-Sunset/wiki/_new"