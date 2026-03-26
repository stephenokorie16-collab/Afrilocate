# AfriLocate by Chikanma Okorie - Quick Commands Reference

## Local Development

### View Website in Browser
```bash
# Method 1: Direct file open (simplest)
# Right-click index.html → Open with browser

# Method 2: Python server
python -m http.server 8000
# Then visit: http://localhost:8000

# Method 3: Python 3
python3 -m http.server 8000
# Then visit: http://localhost:8000

# Method 4: Node.js (if installed)
npm start
# Then visit: http://localhost:8000
```

## Git Commands (Optional - For Version Control)

### Initial Setup
```bash
# Initialize git repository
git init

# Add all files
git add .

# Create first commit
git commit -m "Initial commit: AfriLocate website"

# Add remote repository
git remote add origin https://github.com/your-username/afrilocate.git

# Push to GitHub
git push -u origin main
```

### Regular Updates
```bash
# Check what changed
git status

# Add changes
git add .

# Commit changes
git commit -m "Updated testimonials and pricing"

# Push to GitHub
git push
```

### Useful Git Commands
```bash
# View commit history
git log

# See differences since last commit
git diff

# Undo last commit
git reset HEAD~1

# Switch branches
git checkout -b new-feature
```

## NPM Commands (If using Node.js)

### Installation & Dependencies
```bash
# Install dependencies from package.json
npm install

# Install specific package
npm install package-name

# Install and save to package.json
npm install --save package-name
```

### Scripts
```bash
# Start development server
npm start

# Start with no caching
npm run dev

# Run all scripts in package.json
npm run
```

## File Management

### Copy Files
```bash
# Copy file (Windows)
copy source.txt destination.txt

# Copy file (Mac/Linux)
cp source.txt destination.txt

# Copy folder with contents
cp -r src/ src_backup/
```

### Create Directories
```bash
# Create folder
mkdir new-folder

# Create nested folders
mkdir -p src/components/common
```

### Navigate Directories
```bash
# Change to directory
cd path/to/folder

# Go up one level
cd ..

# Go to home directory
cd ~

# List files and folders
ls                    # Mac/Linux
dir                   # Windows
```

## Deployment Commands

### GitHub Pages
```bash
# Create gh-pages branch
git checkout -b gh-pages

# Push to GitHub Pages
git push origin gh-pages
```

### Netlify CLI
```bash
# Install Netlify CLI
npm install -g netlify-cli

# Login to Netlify
netlify login

# Deploy to Netlify
netlify deploy --prod
```

### Vercel CLI
```bash
# Install Vercel CLI
npm install -g vercel

# Login to Vercel
vercel login

# Deploy to Vercel
vercel --prod
```

## Server Setup (Advanced)

### Using Python SimpleHTTPServer
```bash
# Python 2 (older systems)
python -m SimpleHTTPServer 8000

# Python 3 (modern)
python3 -m http.server 8000
```

### Using Node.js with Express
```bash
# Install Express
npm install express

# Create server.js and run
node server.js
```

### Using Live Server (VS Code Extension)
```bash
# Install globally
npm install -g live-server

# Run in project folder
live-server
```

## Troubleshooting Commands

### Check Node.js Installation
```bash
node --version
npm --version
```

### Check Python Installation
```bash
python --version
python3 --version
```

### Check Git Installation
```bash
git --version
```

### Find Open Ports
```bash
# Windows
netstat -ano | findstr :8000

# Mac/Linux
lsof -i :8000
```

### Kill Process on Port
```bash
# Windows
taskkill /PID process_id /F

# Mac/Linux
kill -9 process_id
```

## Project File Operations

### Back Up Your Project
```bash
# Create backup folder
mkdir afrilocate_backup

# Copy all files to backup
cp -r ./* afrilocate_backup/
```

### Clean Up
```bash
# Remove node_modules folder
rm -rf node_modules

# Remove cache
rm -rf .cache

# Remove build files
rm -rf dist/
```

## Environment Variables

### Create .env File
```bash
# Windows
type nul > .env

# Mac/Linux
touch .env
```

### Sample .env File
```
REACT_APP_API_URL=https://api.example.com
STRIPE_PUBLIC_KEY=pk_test_xxxxx
MAILCHIMP_API_KEY=xxxxx
GOOGLE_ANALYTICS_ID=UA-xxxxx
```

## Useful Aliases (Optional)

### Create Shortcuts for Commands
```bash
# Windows PowerShell (add to profile)
Set-Alias -Name startserver -Value "python -m http.server 8000"
Set-Alias -Name gitpush -Value "git add . && git commit -m 'Update' && git push"

# Mac/Linux (add to .bashrc or .zshrc)
alias startserver="python3 -m http.server 8000"
alias gitpush="git add . && git commit -m 'Update' && git push"
```

## Important Reminders

- ✅ Always create a backup before making major changes
- ✅ Test locally before deploying
- ✅ Commit changes regularly with descriptive messages
- ✅ Keep sensitive information in .env files
- ✅ Use .gitignore to exclude unnecessary files
- ✅ Document any custom configurations

## Quick Reference Card

| Task | Command |
|------|---------|
| View website | Open index.html in browser |
| Start server | python -m http.server 8000 |
| Install dependencies | npm install |
| Deploy | netlify deploy --prod |
| Check status | git status |
| Save work | git commit -m "message" |
| Upload to GitHub | git push |

---

**Need more help?**
- See `IMPLEMENTATION_GUIDE.md` for deployment details
- See `GETTING_STARTED.md` for basic setup
- See `FILE_GUIDE.md` for file structure
- See `README.md` for project overview
