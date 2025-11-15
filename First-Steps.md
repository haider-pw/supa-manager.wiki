# First Steps

Welcome to SupaManager! This guide will walk you through your first steps after installation, from creating your account to setting up your first project.

---

## Table of Contents

1. [Creating Your Account](#creating-your-account)
2. [Understanding the Dashboard](#understanding-the-dashboard)
3. [Creating Your First Organization](#creating-your-first-organization)
4. [Inviting Team Members](#inviting-team-members)
5. [Creating Your First Project](#creating-your-first-project)
6. [Understanding Project Status](#understanding-project-status)
7. [Next Steps](#next-steps)

---

## Creating Your Account

### Access the Studio UI

1. Open your browser and navigate to your SupaManager instance:
   ```
   http://localhost:3000
   ```
   (or your configured domain)

2. You'll see the Supabase Studio login screen with SupaManager branding

### Sign Up

1. **Click "Sign Up"** on the login page

2. **Enter your details:**
   - **Email:** your-email@example.com
   - **Password:** Choose a strong password (min 8 characters)

3. **Click "Sign Up"**

4. You'll be automatically logged in and redirected to the dashboard

> **Note:** If you see "Sign up is disabled", the administrator has disabled public registration. Contact your SupaManager administrator to create an account for you.

### First Login

After signing up, you'll see:
- Empty projects dashboard
- Option to create a new organization
- Your profile in the top-right corner

---

## Understanding the Dashboard

### Main Navigation

The Studio interface includes:

**Top Navigation Bar:**
- **SupaManager Logo** - Click to return to dashboard
- **Organization Selector** - Switch between organizations
- **Profile Menu** - Account settings and logout

**Main Dashboard:**
- **Organizations List** - All organizations you're a member of
- **Projects List** - Projects in the selected organization
- **New Project Button** - Create a new project

### Your Profile

Click your avatar in the top-right to:
- View your profile
- Change password
- View API keys
- Logout

---

## Creating Your First Organization

Organizations are the top-level container for projects in SupaManager. Think of them as teams or companies.

### Step 1: Start Organization Creation

1. **Click "New Organization"** button on the dashboard
2. You'll see the organization creation form

### Step 2: Fill Organization Details

**Organization Name:**
- Choose a descriptive name (e.g., "Acme Corp", "My Personal Projects")
- This is the display name shown throughout the UI

**Organization Slug:**
- A URL-friendly identifier (e.g., "acme-corp", "my-projects")
- Must be unique across your SupaManager instance
- Can only contain lowercase letters, numbers, and hyphens
- Cannot be changed after creation

**Example:**
```
Name: Acme Corporation
Slug: acme-corp
```

### Step 3: Create Organization

1. **Click "Create Organization"**
2. Your organization will be created immediately
3. You'll be redirected to the organization dashboard

### Organization Roles

When you create an organization, you automatically become the **Owner** with full permissions:

| Role | Permissions |
|------|-------------|
| **Owner** | Full access - manage members, create/delete projects, billing |
| **Member** | Create and manage projects, view organization |
| **Read-only** | View projects and organization details only |

---

## Inviting Team Members

> **Coming Soon:** Team member invitation is planned for a future release. Currently, you need to share credentials or create individual organizations.

### Current Workaround

**Option 1: Share organization credentials**
- Not recommended for production use
- All members would use the same account

**Option 2: Multiple organizations**
- Each team member creates their own organization
- Suitable for development/testing environments

---

## Creating Your First Project

> **Important:** Project provisioning is not yet fully implemented. Projects will be created in the database but won't automatically spin up Supabase infrastructure. See [Home#current-status](Home#current-status) for details.

### Step 1: Navigate to Organization

1. Ensure you're in the correct organization
2. Use the organization selector if needed

### Step 2: Start Project Creation

1. **Click "New Project"** button
2. You'll see the project creation form

### Step 3: Fill Project Details

**Project Name:**
- Descriptive name for your project (e.g., "Production App", "Dev Environment")
- This is shown throughout the UI

**Database Password:**
- Strong password for your project's PostgreSQL database
- **Important:** Save this password securely - you'll need it to connect
- Must be at least 8 characters

**Region:**
- Select the geographic region for your project
- Choose the region closest to your users for best performance
- **Note:** Currently for display only - provisioning not implemented

**Organization:**
- Pre-selected to your current organization
- Can be changed if you're a member of multiple organizations

**Example:**
```
Project Name: My Production App
Database Password: your-secure-password-here
Region: US East (Ohio)
Organization: Acme Corporation
```

### Step 4: Create Project

1. **Click "Create Project"**
2. The project will be created in the management database
3. You'll see the project in your dashboard

### What Gets Created

Currently, when you create a project:

✅ **Created:**
- Project record in management database
- Project reference ID (unique identifier)
- Project metadata (name, region, settings)
- Organization association

❌ **Not Yet Created:**
- Actual Supabase infrastructure (PostgreSQL, PostgREST, GoTrue, etc.)
- Project-specific networking
- DNS records
- API endpoints

### Project Details

After creation, click on your project to view:
- **General Settings** - Project name, reference ID, region
- **API Settings** - Project URL, API keys (placeholder data currently)
- **Database** - Connection details (not yet provisioned)
- **Authentication** - Auth settings (not yet functional)

---

## Understanding Project Status

Projects can have different status values:

| Status | Meaning | Current Behavior |
|--------|---------|-----------------|
| `ACTIVE_HEALTHY` | Project is running and healthy | Not yet available |
| `ACTIVE_UNHEALTHY` | Project is running with issues | Not yet available |
| `PAUSED` | Project is paused | Not yet implemented |
| `INACTIVE` | Project is stopped | Not yet implemented |
| `UNKNOWN` | Status cannot be determined | **Current default** |

Currently, all projects show as `UNKNOWN` because provisioning is not yet implemented.

### Expected Future Behavior

Once provisioning is implemented:

1. **Creating Project:**
   - Status: `COMING_UP`
   - Services are being provisioned (1-2 minutes)

2. **Project Ready:**
   - Status: `ACTIVE_HEALTHY`
   - All services running normally
   - API endpoints available

3. **Project Issues:**
   - Status: `ACTIVE_UNHEALTHY`
   - Some services may be down
   - Check project logs for details

---

## Next Steps

Now that you have your first organization and project set up:

### Learn More

1. **[Configuration Reference](Configuration-Reference)** - Understand all configuration options
2. **[API Reference](API-Reference)** - Explore the management API
3. **[Architecture Overview](Architecture-Overview)** - Understand how SupaManager works

### For Developers

1. **[Development Guide](Development-Guide)** - Set up development environment
2. **[Contributing](Contributing)** - Help improve SupaManager
3. **[Roadmap](Roadmap)** - See what features are coming

### Monitor Development

SupaManager is under active development:

- **Current Status:** Management API and UI functional
- **Next Milestone:** Project provisioning implementation
- **Timeline:** See [Roadmap](Roadmap) for details

### Get Help

- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[FAQ](FAQ)** - Frequently asked questions
- **[Discord](https://discord.gg/4k5HRe6YEp)** - Community support

---

## Common Questions

### Can I use my projects yet?

Not yet. Projects are created in the management database but don't have actual Supabase infrastructure running. This is being implemented in the next phase.

### What can I do right now?

You can:
- Create accounts and organizations
- Create project metadata
- Explore the Studio UI
- Test the management API
- Prepare your configuration for when provisioning is ready

### When will provisioning be available?

Project provisioning is the next major milestone. Follow the [Roadmap](Roadmap) for updates.

### Can I help with development?

Yes! Check the [Contributing](Contributing) guide to get started.

---

**Ready to dive deeper?** Check out the [Architecture Overview](Architecture-Overview) to understand how SupaManager works under the hood.
