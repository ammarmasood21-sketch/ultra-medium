# Apex Loop

Front-end-only open-world city driving game. No build step, no backend. Needs internet (Three.js loads from a CDN).

## Test
Unzip, then double-click `index.html` to open it in Chrome. Press Esc to close settings and drive.

## Push to GitHub
Create an empty repository on github.com, then run inside this folder:

    git init
    git add .
    git commit -m "Apex Loop"
    git branch -M main
    git remote add origin https://github.com/YOUR_NAME/apex-loop.git
    git push -u origin main

## Deploy on Vercel
vercel.com > Add New > Project > import the repository.
Framework preset: Other. Leave build command and output directory empty. Deploy.
