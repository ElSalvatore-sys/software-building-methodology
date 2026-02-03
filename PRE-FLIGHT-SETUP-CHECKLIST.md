# Pre-Flight Setup Checklist

> **Purpose**: Complete this checklist BEFORE starting any new project or analyzing an existing one.
> **Time Required**: 15-30 minutes
> **Result**: All infrastructure ready, MCPs configured, zero blockers during development.

---

## The Golden Rule

```
Do NOT start development until this checklist is 100% complete.
Every minute spent here saves hours of debugging later.
```

---

## Quick Reference Card

Print this or keep it visible:

```
┌─────────────────────────────────────────────────────────────┐
│  PRE-FLIGHT CHECKLIST - QUICK VERSION                       │
├─────────────────────────────────────────────────────────────┤
│  □ 1. GitHub repo created + MCP configured                  │
│  □ 2. Supabase project created + MCP configured             │
│  □ 3. Vercel project linked (optional for new projects)     │
│  □ 4. Local environment ready (.env.local created)          │
│  □ 5. Dependencies installed (npm install)                  │
│  □ 6. Test connection works (npm run dev)                   │
└─────────────────────────────────────────────────────────────┘
```

---

## Part 1: GitHub Setup

### Step 1.1: Create Repository (New Projects Only)

**For NEW projects:**
```bash
# Option A: Via GitHub CLI
gh repo create [project-name] --private --clone

# Option B: Via GitHub Web
# 1. Go to github.com/new
# 2. Name: [project-name]
# 3. Private: Yes
# 4. Initialize with README: Yes
# 5. .gitignore: Node
# 6. License: MIT (or your choice)
```

**For EXISTING projects:**
```bash
# Verify remote is set
git remote -v
# Should show: origin git@github.com:eldiaploo/[project-name].git
```

### Step 1.2: Configure GitHub MCP

**Location**: Claude Desktop → Settings → MCP Servers

**Required Configuration**:
```json
{
  "github": {
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-github"],
    "env": {
      "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_xxxxxxxxxxxxxxxxxxxx"
    }
  }
}
```

**How to get the token**:
1. Go to: github.com → Settings → Developer Settings → Personal Access Tokens → Fine-grained tokens
2. Click "Generate new token"
3. Name: "Claude Code MCP"
4. Expiration: 90 days (or custom)
5. Repository access: All repositories (or select specific ones)
6. Permissions needed:
   - Contents: Read and write
   - Metadata: Read
   - Pull requests: Read and write
   - Issues: Read and write
   - Workflows: Read and write

**Verification**:
```bash
# In Claude Code, test with:
"List my GitHub repositories"
# Should return your repos without error
```

**Checkbox**: 
- [ ] GitHub token generated
- [ ] Token added to MCP config
- [ ] Verified working in Claude Code

---

## Part 2: Supabase Setup (Per Project)

### Step 2.1: Create Supabase Project

**For NEW projects:**
1. Go to: supabase.com/dashboard
2. Click "New Project"
3. Fill in:
   - Organization: Your org
   - Name: `[project-name]` (e.g., "bloghead", "wiesbaden-after-dark")
   - Database Password: Generate strong password → **SAVE THIS**
   - Region: Frankfurt (eu-central-1) for German compliance
   - Pricing Plan: Free tier is fine for development

4. Wait 2-3 minutes for project to provision

**For EXISTING projects:**
1. Go to: supabase.com/dashboard
2. Find your project
3. Note the project reference ID (in URL: `supabase.com/project/[REF_ID]`)

### Step 2.2: Get Supabase Credentials

**Location**: Supabase Dashboard → Project Settings → API

**You need these values**:
```
Project URL:        https://[ref-id].supabase.co
Anon/Public Key:    eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Service Role Key:   eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9... (KEEP SECRET)
Database Password:  [the one you saved when creating]
```

### Step 2.3: Configure Supabase MCP (Per Project)

**IMPORTANT**: Each project needs its own Supabase MCP configuration!

**Location**: Claude Desktop → Settings → MCP Servers

**Configuration for specific project**:
```json
{
  "supabase-[project-name]": {
    "command": "npx",
    "args": ["-y", "@supabase/mcp-server"],
    "env": {
      "SUPABASE_URL": "https://[ref-id].supabase.co",
      "SUPABASE_SERVICE_ROLE_KEY": "eyJ...[your-service-role-key]"
    }
  }
}
```

**Example for Bloghead**:
```json
{
  "supabase-bloghead": {
    "command": "npx",
    "args": ["-y", "@supabase/mcp-server"],
    "env": {
      "SUPABASE_URL": "https://abc123xyz.supabase.co",
      "SUPABASE_SERVICE_ROLE_KEY": "eyJhbGciOi..."
    }
  }
}
```

**Example for WiesbadenAfterDark**:
```json
{
  "supabase-wiesbaden": {
    "command": "npx",
    "args": ["-y", "@supabase/mcp-server"],
    "env": {
      "SUPABASE_URL": "https://def456uvw.supabase.co",
      "SUPABASE_SERVICE_ROLE_KEY": "eyJhbGciOi..."
    }
  }
}
```

### Step 2.4: Verification

```bash
# In Claude Code, test with:
"List all tables in the [project-name] Supabase database"
# Should return table list without error
```

**Checkbox**:
- [ ] Supabase project created
- [ ] Project URL noted
- [ ] Anon key noted
- [ ] Service role key noted (kept secret)
- [ ] MCP config added for this specific project
- [ ] Verified working in Claude Code

---

## Part 3: Vercel Setup (Optional for New Projects)

### Step 3.1: Create Vercel Project

**For NEW projects:**
```bash
# Option A: Via Vercel CLI
npm i -g vercel
vercel login
vercel link  # In your project directory

# Option B: Via Vercel Dashboard
# 1. Go to vercel.com/new
# 2. Import Git Repository
# 3. Select your GitHub repo
# 4. Configure:
#    - Framework: Vite (or Next.js)
#    - Root Directory: ./
#    - Build Command: npm run build
#    - Output Directory: dist
```

**Checkbox**:
- [ ] Vercel account connected to GitHub
- [ ] Vercel project created/linked

---

## Part 4: Local Environment Setup

### Step 4.1: Create Environment File

```bash
# In your project root
cp .env.example .env.local  # If example exists

# Or create new
touch .env.local
```

### Step 4.2: Add Required Variables

**Minimum required for most projects**:
```bash
# .env.local

# Supabase (REQUIRED)
VITE_SUPABASE_URL=https://[ref-id].supabase.co
VITE_SUPABASE_ANON_KEY=eyJ...

# App Config
VITE_APP_URL=http://localhost:5173
VITE_APP_NAME="[Project Name]"
```

### Step 4.3: Verify .gitignore

```bash
# Make sure .env.local is ignored
cat .gitignore | grep env

# Should include:
# .env
# .env.local
# .env*.local
```

**Checkbox**:
- [ ] .env.local created
- [ ] Supabase credentials added
- [ ] File is gitignored

---

## Part 5: MCP Pre-Flight Verification

Run this command in Claude Code to verify all MCPs are working:

```
"Run MCP pre-flight check for [project-name]:
1. Test GitHub MCP - list recent commits
2. Test Supabase MCP - list all tables  
3. Test filesystem MCP - list project directory
4. Report any failures"
```

**Expected Output**:
```
✅ GitHub MCP: Connected (eldiaploo/[project-name])
✅ Supabase MCP: Connected (X tables found)
✅ Filesystem MCP: Connected (project at /Users/eldiaploo/Developer/[project])
✅ All critical MCPs operational
```

---

## Project-Specific Quick Setup

### For Bloghead

```markdown
# Bloghead Pre-Flight

## Get Credentials
1. Go to supabase.com/dashboard
2. Find the Bloghead project
3. Project Settings → API
4. Copy: Project URL + Service Role Key

## Add MCP Config
In Claude Desktop settings, add:
{
  "supabase-bloghead": {
    "command": "npx",
    "args": ["-y", "@supabase/mcp-server"],
    "env": {
      "SUPABASE_URL": "[paste-url]",
      "SUPABASE_SERVICE_ROLE_KEY": "[paste-key]"
    }
  }
}

## Verify
Restart Claude Desktop, then ask:
"List all tables in the Bloghead database"
```

### For WiesbadenAfterDark

```markdown
# WiesbadenAfterDark Pre-Flight

## Get Credentials
1. Go to supabase.com/dashboard
2. Find the WiesbadenAfterDark project
3. Project Settings → API
4. Copy: Project URL + Service Role Key

## Add MCP Config
{
  "supabase-wiesbaden": {
    "command": "npx",
    "args": ["-y", "@supabase/mcp-server"],
    "env": {
      "SUPABASE_URL": "[paste-url]",
      "SUPABASE_SERVICE_ROLE_KEY": "[paste-key]"
    }
  }
}

## Verify
Restart Claude Desktop, then ask:
"List all tables in the WiesbadenAfterDark database"
```

---

## Time Investment

| Task | Time | One-Time or Per-Project |
|------|------|-------------------------|
| GitHub token setup | 5 min | One-time |
| Supabase project creation | 5 min | Per project |
| Supabase MCP config | 2 min | Per project |
| Local env setup | 5 min | Per project |
| Verification | 5 min | Per project |
| **Total (new project)** | **~25 min** | |
| **Total (existing project)** | **~10 min** | |

---

## What Happens If You Skip This?

| Skipped Item | Consequence |
|--------------|-------------|
| GitHub MCP | Manual git commands, slower workflow |
| Supabase MCP | Cannot auto-analyze database, manual SQL |
| Environment file | App won't connect to services |
| Verification | Discover problems mid-development, waste time |

**Bottom line**: 25 minutes of setup saves 5+ hours of debugging.
