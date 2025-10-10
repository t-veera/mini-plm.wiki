# Welcome to Mini-PLM Wiki

> **A Product Lifecycle Management system built from 10+ product development projects. Designed for small teams who need structure without enterprise complexity.**

## The Story Behind Mini-PLM

I've built over 10 products across embedded systems, IoT, and hardware-software integration. None achieved market success. But through those experiences working with teams of up to 9 people, I learned what actually breaks product development:

### The Problems That Keep Repeating

- **Information scattered everywhere**: CAD files on one computer, schematics on another, firmware in Git, test data in Excel sheets
- **Lost decision context**: Six months later, nobody remembers *why* we chose that approach over the alternatives
- **Review theater**: Stage-gate meetings happened, but the actual artifacts were disconnected from the discussion
- **Geographic friction**: Needed to be physically in the office with a specific desktop just to open files for remote discussions

**The breaking point:** During the solar mill project, stakeholders wanted us to add batteries. Our cost analysis, environmental testing data, and service capability assessment were scattered across different systems. What should have been a 1-hour discussion with all the facts visible took weeks to piece together.

### What Mini-PLM Actually Solves

Mini-PLM makes three things visible that are usually invisible:

**1. Decision Context**
- Not just *what* you built, but *why* you built it that way
- Consequence mapping across cost, capability, and market needs
- Stage-gate reviews connected to actual artifacts

**2. Information Connections**
- All files for a stage or iteration in one place
- Revision history with change descriptions
- Cost data attached to design files

**3. Development Patterns**
- Your actual development process (not someone else's methodology)
- Flexible stages and iterations that match how you work
- Project history that teaches new team members

### What This Is (and Isn't)

**What it IS:**
- Lightweight PLM that runs on any server with Docker
- Universal file viewer - STL, PDF, CAD, code, Excel, images
- Automatic revision control without manual version naming
- Your data stays on your infrastructure

**What it ISN'T:**
- Not trying to be Teamcenter or Windchill
- Not enforcing a rigid methodology
- Not enterprise feature bloat you'll never use
- Not a cloud service with monthly fees

---

## Wiki Contents

### 📚 **Core Concepts**
Understanding the frameworks Mini-PLM operationalizes:
- [[Mental Models, Frameworks & Systems]](#) - How product teams actually think vs. how they operate
- [[When to Hold, When to Pivot]](#) - Decision frameworks for product direction
- [[The Integrated Innovation Lifecycle]](#) - Combining agile iterations with stage-gate checkpoints

### 🎯 **Getting Started**
Practical setup and usage:
- [[Installation](https://github.com/t-veera/mini-plm#-installation)](https://github.com/t-veera/mini-plm#-installation) - Quick install with Docker
- [[Your First Product]](#) - Set up stages and iterations
- [[Understanding Stages vs Iterations]](#) - When to use which

### 💡 **Best Practices**
Patterns that work in real projects:
- [[Organizing Your Development Process]](#)
- [[Decision Checkpoints & Reviews]](#)
- [[File Naming Conventions]](#)
- [[Cost Tracking & BOM Management]](#)

### 📖 **Case Studies**
Real examples from real projects:
- [[Solar Mill Project]](#) - When holding course was the right decision
- [[Example Product Structures]](#) - Different ways to organize different product types

---

## Current Capabilities

**File Management:**
- ✅ Upload any file type, stored locally on your server
- ✅ Automatic revision control with date stamps
- ✅ Preview: STL (3D viewer), PDF, Excel, code, CAD (DXF), images, Markdown
- ✅ Cost tracking: Add price and quantity to individual files

**Process Management:**
- ✅ Flexible stages (⛩️) and iterations (🥁) 
- ✅ Click-to-upload: Click any stage/iteration to add files
- ✅ Change documentation: Describe what changed with each upload
- ✅ Full revision history with dates and descriptions

**Coming Next:**
- 📊 BOM Dashboard with component cost tracking
- 👥 User management and permissions  
- 📈 Development metrics
- 🔧 KiCad, STEP, DOCX preview

---

## Who This Is For

Mini-PLM works best for:
- Hardware development teams (5-50 people)
- IoT product development (hardware + firmware/software + mechanical)
- Small manufacturing tracking concept → production
- R&D teams documenting prototyping and validation
- Engineering consultants managing multiple client projects
- Anyone who needs more structure than shared folders but less complexity than enterprise PLM

---

## Contributing

This tool improves through real product development experience:
- Share your decision frameworks in [[Best Practices]](#)
- Add your project examples to [[Case Studies]](#)
- Suggest improvements based on how you actually work

Built by people making real products, for people making real products.

---

*Start with [[Core Concepts]](#) to understand the thinking behind Mini-PLM, or jump to [[Getting Started](https://github.com/t-veera/mini-plm#-installation)](https://github.com/t-veera/mini-plm#-installation) if you want to start building immediately.*