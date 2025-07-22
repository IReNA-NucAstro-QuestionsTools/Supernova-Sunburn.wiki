Welcome to the Supernova-Sunset wiki!

#!/bin/bash

# === CONFIGURATION ===
REPO="yourusername/ccsn-network"  # Replace with your repo name
TMP_DIR="./temp_wiki"
GITURL="https://github.com/$REPO.wiki.git"

echo "📁 Cloning wiki repo..."
rm -rf "$TMP_DIR"
git clone "$GITURL" "$TMP_DIR"

cd "$TMP_DIR" || exit

echo "📄 Creating wiki pages..."

# Create Home.md
cat << EOF > Home.md
# 🔥 Nuclear Reaction Network for Core-Collapse Supernovae (CCSN)

Welcome to the wiki for the \`$REPO\` reaction network code.  
This project models nucleosynthesis and thermonuclear flows in CCSN environments.

📚 Explore the pages in the sidebar to get started!
EOF

# Create Installation.md
cat << EOF > Installation.md
# ⚙️ Installation

## Dependencies

- C++17 compiler
- CMake
- Boost, Eigen
- Python 3 (for plotting)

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
# 🚀 Usage

\`\`\`bash
./network_solver input.yaml
\`\`\`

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