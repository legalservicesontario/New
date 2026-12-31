mkdir -p luvesta-mdp-platform/public/js luvesta-mdp-platform/src luvesta-mdp-platform/docs
cd luvesta-mdp-platform

git init -b main
git remote add origin https://github.com/legalservicesontario/luvesta-mdp-platform.git
cat <<'EOF' > .gitignore
node_modules/
.env
.DS_Store
*.log
dist/
EOF

cat <<'EOF' > package.json
{
  "name": "luvesta-mdp-platform",
  "version": "1.0.0",
  "private": true,
  "main": "src/server.js",
  "scripts": {
    "start": "node src/server.js"
  },
  "dependencies": {
    "cors": "^2.8.5",
    "dotenv": "^16.4.5",
    "express": "^4.19.2",
    "helmet": "^7.1.0",
    "stripe": "^15.0.0"
  }
}
EOF

cat <<'EOF' > README.md
# Luvesta Group — Multi-Page MDP, Clerks & Hospitality Platform
Multi-page portal (`index.html`, `mdp-architecture.html`, `lso-partners.html`, `real-estate-hotels.html`, `ai-integrations.html`) and Express backend for Ontario LSO By-Law 7 alignment.
EOF

git add .
git commit -m "Initial commit: Luvesta Group multi-page MDP scaffold"
git push -u origin main

