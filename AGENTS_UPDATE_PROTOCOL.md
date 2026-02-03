# Agent Update Protocol

## Universal Rule for ALL Projects

**CRITICAL: When working on ANY project in this workspace, you MUST:**

1. **Check for PROJECT_CONTEXT.md** - If it doesn't exist, create it immediately
2. **Read existing context** before making any changes
3. **Update context after EVERY session** - Document what was done, files modified, bugs fixed
4. **Never leave a project undocumented** - Future agents must understand the current state

---

## JolBondhu+ Project Overview

**This workspace contains the JolBondhu+ flood monitoring system:**

| Project | Path | Purpose | Port |
|---------|------|---------|------|
| **Admin Dashboard** | `d:\Hackathon\JolBondhuDashBoard` | Municipal flood control center | 5173 |
| **Citizen App (PWA)** | `d:\Hackathon\JolBondhuApp` | Mobile app for citizens | 5174 |

**Both projects share:**
- Same basin/zone data structure
- Same translations (EN + Assamese)
- Same risk level definitions

**Context Files:**
- `JolBondhuDashBoard\PROJECT_CONTEXT.md` - Admin dashboard context
- `JolBondhuApp\PROJECT_CONTEXT.md` - Citizen app context

---

## When Starting Work on Any Project:

### Step 1: Locate or Create Context (Smart Detection)

**ALGORITHM - Use this to find context:**

```
1. Check Current Directory First:
   Look for ./PROJECT_CONTEXT.md in current working directory
   If found → Use this context ✓

2. Search Parent Directories (Upward - max 3 levels):
   Check ../PROJECT_CONTEXT.md
   Check ../../PROJECT_CONTEXT.md
   Check ../../../PROJECT_CONTEXT.md
   If found → Use that context ✓

3. Search by Project Fingerprint:
   If context not found by path, search all subdirectories of D:\Hackathon\
   Look for PROJECT_CONTEXT.md containing the project fingerprint ID
   If found → Use that context ✓

4. Fallback - Create New Context:
   If no context found anywhere → Create new ./PROJECT_CONTEXT.md
   Use the template from this protocol
   Notify user that new context was created
```

### Step 2: Understand Current State
- What features are implemented?
- What bugs have been fixed?
- What is the file structure?
- What are the known issues?
- What APIs need to be integrated?

### Step 3: Make Your Changes
- Follow existing code patterns
- Maintain bilingual support if present
- Keep demo data working until API is ready
- Test build after every change: `npm run build`
- **Use RELATIVE paths in all comments** (./PROJECT_CONTEXT.md)
- **Never hardcode absolute paths** (D:\Hackathon\...)

### Step 4: Update Context (MANDATORY)
After EVERY session, update PROJECT_CONTEXT.md with:

#### Change History Template:
```markdown
## [DATE] - Agent Session
**Changes Made:**
- Feature: Description of what was added/modified
- Files Modified: filename.jsx, filename2.js, etc.
- Fixes: Bugs fixed and solutions applied
- API Changes: Any endpoints added/modified
- Notes: Important information for future agents
- Testing: Verification steps taken
```

#### Update Checklist:
- [ ] Add new features to "Current Features" section
- [ ] Document files modified in "Change History"
- [ ] Record bugs fixed in "Known Issues & Fixes"
- [ ] Update API integration status if applicable
- [ ] Add new components to "File Structure"
- [ ] Update "Testing Checklist" if new tests added
- [ ] Note any breaking changes or deprecations

---

## Project Relocation & Path Detection

### Handling Moved or Renamed Projects:

**Rule: Always Use RELATIVE Paths**
- ✅ Good: `./PROJECT_CONTEXT.md`
- ❌ Bad: `D:\Hackathon\Testing 2\PROJECT_CONTEXT.md`

**When Project is Moved/Renamed:**
1. Agent detects context using Smart Detection Algorithm above
2. Updates all file references automatically
3. Updates "Project Location History" in context file
4. Continues work seamlessly

**Path Update Protocol:**
```javascript
// In component files, ALWAYS use:
// AGENT: Update PROJECT_CONTEXT.md after any changes
// Location: ./PROJECT_CONTEXT.md  ← RELATIVE PATH
// Protocol: See AGENTS_UPDATE_PROTOCOL.md in workspace root
// RULE: Always maintain context for current and future agents
// NOTE: If context not found here, search parent directories
```

### Context Finder Utility (For Agents):

**Use this logic to locate context:**

```javascript
// Context Detection Pseudo-code:
function findProjectContext() {
  const possiblePaths = [
    './PROJECT_CONTEXT.md',
    '../PROJECT_CONTEXT.md',
    '../../PROJECT_CONTEXT.md',
    '../../../PROJECT_CONTEXT.md'
  ];
  
  // 1. Try relative paths
  for (let path of possiblePaths) {
    if (fileExists(path)) {
      console.log(`Context found at: ${path}`);
      return path;
    }
  }
  
  // 2. Search by fingerprint in workspace
  const projectFingerprint = detectProjectFingerprint();
  const allContexts = searchFiles('D:\Hackathon\', 'PROJECT_CONTEXT.md');
  
  for (let contextPath of allContexts) {
    const content = readFile(contextPath);
    if (content.includes(projectFingerprint)) {
      console.log(`Context found by fingerprint at: ${contextPath}`);
      return contextPath;
    }
  }
  
  // 3. Not found - create new
  console.log('No context found. Creating new...');
  createNewContext('./PROJECT_CONTEXT.md');
  return './PROJECT_CONTEXT.md';
}
```

---

## Critical Reminders for This Workspace:

### Project-Specific Rules:

**For React/Vite Projects:**
- Maintain component structure and naming conventions
- Preserve existing styling (Tailwind classes)
- Keep framer-motion animations working
- Don't remove demo data until API is connected
- Always support bilingual (English + Assamese) if implemented
- **Always use relative paths in comments**

**For Map Components:**
- Use CartoDB Voyager tiles (not OpenStreetMap default)
- Maintain polygon risk colors (High=red, Medium=yellow, Low=green)
- Keep z-index hierarchy (modals must be above maps)
- Preserve fly-to animations on zone selection

**For API Integration:**
- Use polling intervals: 30s (risk), 45s (reports), 60s (rainfall), 120s (polygons)
- Include Authorization: Bearer YOUR_API_KEY in headers
- Base URL: https://api.yourservice.com (placeholder)
- Provide both polling and WebSocket alternatives in comments

### Testing Checklist Before Ending Session:
- [ ] Run `npm run build` - must complete without errors
- [ ] Verify no console errors in browser
- [ ] Check responsive design on mobile/desktop
- [ ] Test language toggle (EN ↔ অসমীয়া)
- [ ] Verify dark mode works
- [ ] Check all interactive elements (buttons, modals, maps)
- [ ] Ensure sidebar hamburger works (collapse/expand)
- [ ] Confirm modals appear above maps (z-index check)
- [ ] **Verify all paths are relative** (not absolute)

---

## File Locations (Use Relative Paths):

**Project Context:**
- Relative: `./PROJECT_CONTEXT.md`
- Search: Use Smart Detection Algorithm
- Fallback: Create new if not found

**This Protocol Document:**
- Relative: `../AGENTS_UPDATE_PROTOCOL.md` (from project folder)
- Absolute: `D:\Hackathon\AGENTS_UPDATE_PROTOCOL.md` (workspace root)

**Remember:** Future agents will depend on your documentation. Be thorough, be clear, be helpful!

---

## Emergency Contacts for Context Issues:

If you encounter:
- **Missing context for critical project** → Use Smart Detection Algorithm, then create new
- **Conflicting information** → Document both versions and ask user for clarification
- **Outdated context** → Update it before proceeding with any work
- **No PROJECT_CONTEXT.md found** → Search parent directories, then create new one
- **Project moved/renamed** → Algorithm will auto-detect, update location history

---

## Example of Good Context Update:

```markdown
## 2026-01-30 - Agent Session
**Changes Made:**
- Feature: Added collapsible sidebar with hamburger toggle
- Files Modified: Sidebar.jsx, App.jsx
- Fixes: Fixed modal z-index issue (changed z-50 to z-[1100])
- API Changes: None (demo data still active)
- Notes: Hamburger button now visible on all screen sizes
- Testing: Verified build successful, all interactive elements work
- Path Updates: Changed all comments to use relative paths
```

---

## Context Update Command (Optional):

Agents can verify context status by checking:
1. Does `./PROJECT_CONTEXT.md` exist?
2. Is it up to date with recent changes?
3. Are all paths in files relative?
4. Is the "Change History" section current?

If NO to any → Update immediately before proceeding.

---

**Remember: Documentation is as important as the code itself!**
**Always use RELATIVE paths so documentation survives moves and renames!**
