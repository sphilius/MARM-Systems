# CLAUDE.md - AI Assistant Guide for MARM Systems

**Purpose:** This document provides comprehensive guidance for AI assistants (Claude, ChatGPT, etc.) working with the MARM Systems codebase.

**Last Updated:** 2025-11-17
**Version:** 2.0
**Target Audience:** AI coding assistants, automated tools, CI/CD systems

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Codebase Structure](#2-codebase-structure)
3. [Architecture & Design Patterns](#3-architecture--design-patterns)
4. [Development Workflows](#4-development-workflows)
5. [Coding Conventions](#5-coding-conventions)
6. [Testing Guidelines](#6-testing-guidelines)
7. [Security Considerations](#7-security-considerations)
8. [Common Tasks](#8-common-tasks)
9. [Debugging & Troubleshooting](#9-debugging--troubleshooting)
10. [Integration Points](#10-integration-points)

---

## 1. Project Overview

### What is MARM?

MARM (Memory Accurate Response Mode) is a dual-purpose AI reliability framework:
- **Protocol:** Copy-paste prompt system for structured memory across any LLM
- **Application:** Production web chatbot with session management, voice synthesis, and file uploads

**Core Technologies:**
- **Backend:** Node.js 16+, Express.js 5.1.0
- **Frontend:** Vanilla JavaScript (ES6 modules), HTML5, CSS3
- **AI Provider:** Replicate API (Meta Llama 4 Maverick - 400B parameters)
- **Testing:** Jest 29.0.0 with Babel
- **Deployment:** Render.com

**Repository:** https://github.com/Lyellr88/MARM-Systems
**Live Demo:** https://marm-systems-chatbot.onrender.com
**License:** MIT

### Key Characteristics

- ✅ **Modular ES6 Architecture:** Clean separation of concerns
- ✅ **Security-First:** Multi-layer XSS protection
- ✅ **Well-Tested:** 74 passing tests, ~42% coverage
- ✅ **Production-Ready:** Live deployment, zero critical bugs
- ✅ **Comprehensive Docs:** 15 markdown files covering all aspects

---

## 2. Codebase Structure

### Directory Layout

```
MARM-Systems/
├── webchat/                          # Main application directory
│   ├── src/                          # Source code
│   │   ├── chatbot/                  # Frontend logic (8 modules)
│   │   │   ├── server.js             # Express server + API proxy (134 lines)
│   │   │   ├── core.js               # Message orchestration (162 lines)
│   │   │   ├── commands.js           # Command handling (520 lines)
│   │   │   ├── chatbot.js            # DOM initialization (438 lines)
│   │   │   ├── ui.js                 # UI interactions (491 lines)
│   │   │   ├── voice.js              # Text-to-speech (354 lines)
│   │   │   ├── state.js              # State management (82 lines)
│   │   │   └── sessionUI.js          # Session UI (203 lines)
│   │   ├── logic/                    # MARM protocol logic (9 modules)
│   │   │   ├── marmLogic.js          # Barrel export aggregator
│   │   │   ├── session.js            # Session lifecycle (225 lines)
│   │   │   ├── notebook.js           # Knowledge library (118 lines)
│   │   │   ├── docs.js               # Doc search (70 lines)
│   │   │   ├── summary.js            # Session summaries (96 lines)
│   │   │   ├── storage.js            # localStorage wrapper (111 lines)
│   │   │   ├── constants.js          # Protocol constants (100 lines)
│   │   │   ├── utils.js              # Validation utilities (43 lines)
│   │   │   └── formatting.js         # Text formatting (5 lines)
│   │   ├── security/                 # Security modules
│   │   │   └── xssProtection.js      # XSS sanitization (176 lines)
│   │   └── replicateHelper.js        # Replicate API client (200+ lines)
│   ├── style/                        # CSS modules
│   │   ├── main.css                  # Master stylesheet (imports)
│   │   ├── base.css                  # Foundation (3,769 lines)
│   │   ├── components.css            # UI components (17,806 lines)
│   │   ├── chat.css                  # Chat interface (3,756 lines)
│   │   ├── command-menu.css          # Command menu (4,715 lines)
│   │   └── animations.css            # Animations (2,769 lines)
│   ├── tests/                        # Jest test suite
│   │   ├── chatbot.test.js           # Core chatbot tests
│   │   ├── logic.test.js             # Logic module tests
│   │   └── security_replicate_html.test.js  # Security tests
│   ├── data/                         # Embedded documentation
│   ├── index.html                    # Main entry point
│   ├── package.json                  # Dependencies & scripts
│   ├── babel.config.js               # Babel configuration
│   └── jest.setup.js                 # Jest setup & mocks
├── media/                            # Screenshots & images
├── README.md                         # Project overview
├── HANDBOOK.md                       # User guide
├── PROTOCOL.md                       # Protocol specification
├── SETUP.md                          # Installation guide
├── ROADMAP.md                        # Future plans
├── CHANGELOG.md                      # Version history
├── CONTRIBUTING.md                   # Contribution guide
├── FAQ.md                            # Common questions
├── DESCRIPTION.md                    # Vision statement
├── UPDATES.md                        # Status report (new)
├── CLAUDE.md                         # This file (new)
└── LICENSE                           # MIT License
```

### Module Responsibilities

**Frontend Layer (`src/chatbot/`):**
- `server.js` → HTTP server, API proxy, static file serving
- `core.js` → Main message handler, rate limiting, retry logic
- `commands.js` → Command parsing (`/log`, `/notebook`, etc.)
- `chatbot.js` → DOM event listeners, initialization
- `ui.js` → Message display, loading indicators, modals
- `voice.js` → Text-to-speech synthesis
- `state.js` → Global application state (singleton)
- `sessionUI.js` → Session list, save/load/delete UI

**Logic Layer (`src/logic/`):**
- `marmLogic.js` → Barrel export for clean imports
- `session.js` → Session CRUD, context building, pruning
- `notebook.js` → User knowledge library management
- `docs.js` → Documentation keyword search
- `summary.js` → Session compilation, reseed blocks
- `storage.js` → localStorage wrapper, multi-tab sync
- `constants.js` → Protocol version, MARM text, limits
- `utils.js` → Validation functions, token estimation
- `formatting.js` → Text formatting utilities

**Security Layer (`src/security/`):**
- `xssProtection.js` → Three-tier sanitization system

**API Layer:**
- `replicateHelper.js` → Replicate API client, retry logic

### Import Patterns

**Barrel Exports (`marmLogic.js`):**
```javascript
import {
  createSession,
  getSessionContext,
  getAllNotebooks,
  searchDocs,
  MARM_PROTOCOL_TEXT
} from './logic/marmLogic.js';
```

**State Management:**
```javascript
import { getState, updateState } from './state.js';
const state = getState();
updateState({ isMarmActive: true });
```

**Security:**
```javascript
import { sanitizeText, sanitizeHTMLStrict } from '../security/xssProtection.js';
```

---

## 3. Architecture & Design Patterns

### Core Patterns

**1. Modular Monolith**
- Single deployment unit with clean module boundaries
- ES6 modules for compile-time dependencies
- No circular dependencies

**2. Barrel Pattern**
- `marmLogic.js` re-exports submodules
- Simplifies imports: `import { ... } from './marmLogic.js'`
- Maintains clear module boundaries

**3. Singleton State**
- `state.js` exports single state object
- Access via `getState()` (defensive copy)
- Mutations via `updateState()` (validation)

**4. Session-Based Context Injection**
- System prompt = protocol + history + notebook + docs + user message
- Built in `getSessionContext()` (session.js:104-145)
- Max 35,000 chars per session

**5. Multi-Tab Synchronization**
- `storage` event listener for cross-tab updates
- `focus` event listener for data refresh
- Centralized in `storage.js`

**6. XSS Protection Layers**
```
User Input
    ↓
sanitizeText() → Remove HTML entities
    ↓
stripHTML() → Remove all tags (storage)
    ↓
sanitizeHTMLStrict() → Whitelist tags (display)
```

**7. Memory Leak Prevention**
- `trackableTimeout()`, `trackableInterval()`, `trackableEventListener()`
- Cleanup functions in each module
- Centralized coordination

**8. Retry & Resilience**
- 2 retries in `core.js:handleUserInput()`
- 5 retries in `replicateHelper.js:generateContent()`
- Exponential backoff-like delays

### Data Flow

**User Message Flow:**
```
User types message
    ↓
[core.js] handleUserInput()
    ├─ Rate limit check (1000ms cooldown)
    ├─ Length validation (≤15,000 chars)
    ├─ Type check (must be string)
    ├─ Command detection (starts with '/')
    │   └─ [commands.js] handleCommand()
    │       └─ executeWithContext() → AI call
    └─ Standard message
        ├─ MARM active?
        │   ├─ [session.js] getSessionContext()
        │   ├─ [notebook.js] getAllNotebooks()
        │   └─ [docs.js] searchDocs()
        ├─ [replicateHelper.js] generateContent()
        │   ├─ POST /api/replicate
        │   ├─ Retry on failure (max 5)
        │   └─ Poll prediction
        ├─ [xssProtection.js] sanitizeHTMLStrict()
        ├─ [ui.js] appendMessage()
        ├─ [voice.js] speakText() (if enabled)
        └─ [session.js] updateSessionHistory()
```

**Session Persistence Flow:**
```
User sends message
    ↓
[session.js] updateSessionHistory()
    ├─ Append to session.history[]
    ├─ Check size (prune if >35,000 chars)
    ├─ Update notebookSize counter
    └─ [storage.js] saveToStorage()
        ├─ Serialize to JSON
        ├─ localStorage.setItem()
        └─ Broadcast to other tabs (storage event)
```

### State Management

**Global State Object:**
```javascript
{
  isMarmActive: boolean,      // Protocol toggle
  currentSessionId: string,   // Active session ID
  isDarkMode: boolean,        // Theme preference
  voiceEnabled: boolean       // TTS toggle
}
```

**Session Object:**
```javascript
{
  id: string,                 // UUID
  name: string,               // User-provided name
  history: Array<{            // Message history
    role: 'user' | 'bot',
    content: string,
    timestamp: number
  }>,
  notebook: Map<string, {     // Knowledge library
    key: string,
    value: string,
    size: number
  }>,
  notebookSize: number,       // Total chars in notebook
  created: number,            // Timestamp
  lastModified: number        // Timestamp
}
```

### Performance Optimizations

**1. Regex Caching**
- Pre-compiled patterns in `xssProtection.js`
- Reduces GC pressure

**2. Context Trimming**
- Removes oldest history when >35,000 chars
- Preserves notebook over history

**3. Token Estimation**
- Quick calculation: `length / 3.5`
- Prevents context overflow

**4. Event Listener Cleanup**
- Trackable listeners prevent leaks
- Module cleanup functions

**5. Connection Warming (Stubbed)**
- Infrastructure exists in `replicateHelper.js`
- Not yet active (optimization opportunity)

---

## 4. Development Workflows

### Getting Started

**1. Clone & Setup:**
```bash
git clone https://github.com/Lyellr88/MARM-Systems.git
cd MARM-Systems/webchat
npm install
```

**2. Environment Configuration:**
```bash
# Create .env file
echo "REPLICATE_API_TOKEN=your_token_here" > .env
```

**3. Development Server:**
```bash
npm start  # Starts Express on port 8080
# Open http://localhost:8080
```

### Making Changes

**Before Editing:**
1. Read relevant module documentation in this file
2. Check existing tests in `tests/` directory
3. Review `UPDATES.md` for current status
4. Ensure you understand data flow

**During Editing:**
1. Maintain ES6 module syntax (`import`/`export`)
2. Follow existing naming conventions
3. Add JSDoc comments for new functions
4. Update tests if changing behavior
5. Check for XSS vulnerabilities

**After Editing:**
1. Run tests: `npm test` (note: script needs fixing)
2. Test manually in browser
3. Check browser console for errors
4. Verify dark mode compatibility
5. Update relevant documentation

### Testing Workflow

**Run Tests (Current):**
```bash
cd webchat
npx jest  # Direct Jest invocation
```

**Run Specific Test:**
```bash
npx jest tests/chatbot.test.js
```

**Run with Coverage:**
```bash
npx jest --coverage
```

**Writing Tests:**
1. Use jsdom environment (already configured)
2. Import mocks from `jest.setup.js`
3. Follow existing test patterns
4. Test both success and failure cases
5. Mock external dependencies (Replicate API, localStorage)

**Test Structure:**
```javascript
import { functionToTest } from '../src/module.js';

describe('Module Name', () => {
  beforeEach(() => {
    // Setup
  });

  afterEach(() => {
    // Cleanup
  });

  test('should do expected behavior', () => {
    // Arrange
    // Act
    // Assert
  });
});
```

### Deployment Workflow

**Current Deployment (Render.com):**
1. Push to `MARM-main` branch on GitHub
2. Render auto-deploys on push
3. Verify at https://marm-systems-chatbot.onrender.com

**Environment Variables (Render):**
- `REPLICATE_API_TOKEN` → Set in Render dashboard

**Build Command:** None (Node.js app, no build step)
**Start Command:** `node src/chatbot/server.js`

### Version Control

**Branch Strategy:**
- `MARM-main` → Production branch
- Feature branches → `feature/description`
- Bug fixes → `fix/description`

**Commit Conventions:**
```
feat: Add new feature
fix: Fix bug
docs: Update documentation
test: Add tests
refactor: Code restructure
style: Formatting changes
chore: Maintenance tasks
```

**PR Process:**
1. Create feature branch
2. Make changes with tests
3. Update documentation
4. Create PR to `MARM-main`
5. Wait for review
6. Merge after approval

---

## 5. Coding Conventions

### JavaScript Style

**ES6 Modules:**
```javascript
// ✅ Good
import { moduleFunction } from './module.js';
export function myFunction() { ... }

// ❌ Bad
const module = require('./module');
module.exports = { ... };
```

**Naming Conventions:**
```javascript
// Variables & functions: camelCase
const sessionId = '123';
function getUserInput() { ... }

// Constants: UPPER_SNAKE_CASE
const MAX_SESSION_LIMIT = 50;
const MARM_PROTOCOL_TEXT = '...';

// Classes: PascalCase (rare in this codebase)
class SessionManager { ... }

// Private/internal: leading underscore (optional)
function _internalHelper() { ... }
```

**Function Style:**
```javascript
// ✅ Prefer named functions for debugging
export function handleUserInput(message) {
  // ...
}

// ⚠️ Use arrow functions for callbacks
setTimeout(() => {
  cleanup();
}, 1000);

// ❌ Avoid anonymous functions in exports
export default () => { ... };  // Hard to debug
```

**Error Handling:**
```javascript
// ✅ Good - Try/catch with specific handling
try {
  const result = await apiCall();
  return result;
} catch (error) {
  console.error('[MARM DEBUG] API call failed:', error.name, error.message);
  return null;
}

// ❌ Bad - Silent failures
try {
  await apiCall();
} catch (e) {
  // Nothing
}
```

**Comments:**
```javascript
// ✅ Good - Explain WHY, not WHAT
// Rate limiting prevents API abuse and ensures fair usage
const RATE_LIMIT_MS = 1000;

// ❌ Bad - Obvious comments
// Set rate limit to 1000
const RATE_LIMIT_MS = 1000;
```

### HTML/CSS Conventions

**HTML Structure:**
```html
<!-- Use semantic HTML5 elements -->
<main class="chat-container">
  <section class="chat-messages" id="chatMessages">
    <article class="message user-message">...</article>
  </section>
</main>

<!-- Use data attributes for JavaScript hooks -->
<button data-action="save-session" class="btn-primary">Save</button>
```

**CSS Naming (BEM-inspired):**
```css
/* Block */
.chat-message { }

/* Element */
.chat-message__content { }
.chat-message__timestamp { }

/* Modifier */
.chat-message--user { }
.chat-message--bot { }
```

**CSS Custom Properties:**
```css
:root {
  --color-primary: #6366f1;
  --color-secondary: #f59e0b;
  --spacing-unit: 0.5rem;
}

.element {
  color: var(--color-primary);
  padding: calc(var(--spacing-unit) * 2);
}
```

### File Organization

**Module Size:**
- Target: < 300 lines per module
- Current largest: `ui.js` (491 lines) - consider splitting
- Split when single responsibility is violated

**File Naming:**
```
✅ camelCase.js      (moduleHelper.js, sessionUI.js)
✅ PascalCase.css    (components.css, animations.css)
❌ snake_case.js     (module_helper.js)
❌ kebab-case.js     (module-helper.js)
```

**Import Order:**
```javascript
// 1. External dependencies
import express from 'express';
import dotenv from 'dotenv';

// 2. Internal modules (absolute paths)
import { getState } from './state.js';
import { sanitizeText } from '../security/xssProtection.js';

// 3. Constants and configuration
import { MARM_PROTOCOL_TEXT } from './constants.js';

// 4. Types (if using TypeScript in future)
// import type { Session } from './types.js';
```

---

## 6. Testing Guidelines

### Current Test Coverage

**Coverage by Module:**
- Voice: 13 tests
- UI: 16 tests
- State/Session: 15 tests
- Commands: 15 tests
- Security/Logic: 15 tests
- **Total:** 74 passing tests (~42% coverage)

**Coverage Gaps:**
- `replicateHelper.js` (no tests)
- `storage.js` (minimal tests)
- `docs.js` (no tests)
- `summary.js` (no tests)
- Integration tests (none)
- E2E tests (none)

### Testing Principles

**1. Unit Tests:**
- Test single function in isolation
- Mock external dependencies
- Fast execution (< 100ms per test)

**2. Integration Tests:**
- Test module interactions
- Use minimal mocking
- Medium execution time

**3. E2E Tests (Not yet implemented):**
- Test full user workflows
- Real browser environment
- Slow execution (acceptable)

### Mock Usage

**localStorage Mock (from jest.setup.js):**
```javascript
// Already available in tests
localStorage.setItem('key', 'value');
const value = localStorage.getItem('key');
```

**speechSynthesis Mock:**
```javascript
// Already available in tests
const utterance = new SpeechSynthesisUtterance('text');
speechSynthesis.speak(utterance);
```

**Replicate API Mock (create if needed):**
```javascript
jest.mock('../src/replicateHelper.js', () => ({
  generateContent: jest.fn().mockResolvedValue({
    text: () => 'Mock response'
  })
}));
```

### Test Examples

**Simple Unit Test:**
```javascript
import { stripHTML } from '../src/logic/utils.js';

test('stripHTML removes all HTML tags', () => {
  const input = '<script>alert("xss")</script>Hello';
  const expected = 'Hello';
  expect(stripHTML(input)).toBe(expected);
});
```

**State Management Test:**
```javascript
import { getState, updateState } from '../src/chatbot/state.js';

test('updateState modifies state correctly', () => {
  updateState({ isMarmActive: true });
  const state = getState();
  expect(state.isMarmActive).toBe(true);
});
```

**Async Test:**
```javascript
import { generateContent } from '../src/replicateHelper.js';

test('generateContent retries on failure', async () => {
  // Mock implementation
  const result = await generateContent([{ role: 'user', content: 'test' }]);
  expect(result).toBeDefined();
});
```

### Coverage Goals

**Target Coverage (by end of 2025):**
- Overall: 60%+
- Critical paths: 80%+
- Security modules: 90%+
- UI modules: 50%+ (harder to test)

**How to Increase Coverage:**
1. Add tests for `replicateHelper.js` (high priority)
2. Add integration tests for command flow
3. Add E2E tests for user workflows
4. Mock Replicate API in tests
5. Test error handling paths

---

## 7. Security Considerations

### XSS Protection System

**Three-Tier Sanitization:**

**Level 1: `sanitizeText()` - Plain Text**
```javascript
// Use for: User input that should be plain text only
const safe = sanitizeText(userInput);
// Converts: <script> → &lt;script&gt;
```

**Level 2: `sanitizeHTML()` - Safe HTML**
```javascript
// Use for: Content that may contain formatting
const safe = sanitizeHTML(userInput);
// Removes: <script>, <iframe>, <object>, <embed>, <form>
// Allows: Basic formatting tags
```

**Level 3: `sanitizeHTMLStrict()` - Whitelist Only**
```javascript
// Use for: Display in chat messages
const safe = sanitizeHTMLStrict(userInput);
// Allows ONLY: <p>, <br>, <strong>, <b>, <em>, <i>, <u>, <a>, <ul>, <ol>, <li>, <code>, <pre>, <span>
// Removes everything else
```

### Security Checklist for New Code

**When adding user input handling:**
- [ ] Sanitize on input (Level 1 or 2)
- [ ] Strip HTML before storage
- [ ] Sanitize strictly on display (Level 3)
- [ ] Validate length limits
- [ ] Check for malicious patterns

**When adding API endpoints:**
- [ ] Validate request body
- [ ] Check authentication (API key)
- [ ] Rate limit requests
- [ ] Sanitize response before sending
- [ ] Add error handling

**When modifying storage:**
- [ ] Encrypt sensitive data (if any)
- [ ] Validate before storage
- [ ] Check quota before writing
- [ ] Handle storage errors gracefully

**When rendering HTML:**
- [ ] Use `sanitizeHTMLStrict()` always
- [ ] Never use `innerHTML` with unsanitized data
- [ ] Use `textContent` for plain text
- [ ] Validate URLs before rendering links

### Common Vulnerabilities to Avoid

**1. XSS (Cross-Site Scripting):**
```javascript
// ❌ VULNERABLE
chatMessage.innerHTML = userInput;

// ✅ SAFE
import { sanitizeHTMLStrict } from '../security/xssProtection.js';
chatMessage.innerHTML = sanitizeHTMLStrict(userInput);
```

**2. Prototype Pollution:**
```javascript
// ❌ VULNERABLE
Object.assign(target, userInput);

// ✅ SAFE
const allowed = ['key1', 'key2'];
Object.keys(userInput).forEach(key => {
  if (allowed.includes(key)) {
    target[key] = userInput[key];
  }
});
```

**3. SSRF (Server-Side Request Forgery):**
```javascript
// ❌ VULNERABLE
const response = await fetch(userProvidedUrl);

// ✅ SAFE
const allowedHosts = ['api.replicate.com'];
const url = new URL(userProvidedUrl);
if (!allowedHosts.includes(url.hostname)) {
  throw new Error('Invalid URL');
}
```

**4. Path Traversal:**
```javascript
// ❌ VULNERABLE
const filePath = `./data/${userInput}.md`;

// ✅ SAFE
const safeName = userInput.replace(/[^a-zA-Z0-9-_]/g, '');
const filePath = `./data/${safeName}.md`;
```

### Security Resources

- **OWASP Top 10:** https://owasp.org/www-project-top-ten/
- **XSS Prevention:** https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html
- **Content Security Policy:** https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP

---

## 8. Common Tasks

### Adding a New MARM Command

**1. Update Constants (if needed):**
```javascript
// src/logic/constants.js
export const MARM_COMMANDS = {
  START: '/start marm',
  LOG: '/log',
  NOTEBOOK: '/notebook',
  NEW_COMMAND: '/newcommand'  // Add here
};
```

**2. Add Command Handler:**
```javascript
// src/chatbot/commands.js
export async function handleCommand(command, appendMessage) {
  // ... existing commands ...

  if (command.startsWith('/newcommand')) {
    const args = command.substring('/newcommand'.length).trim();

    // Parse arguments
    // Execute command logic
    // Return result

    appendMessage('System', 'Command executed', 'bot');
    return;
  }
}
```

**3. Add to Command Menu:**
```javascript
// src/chatbot/chatbot.js (or modify HTML template)
const commandMenuItem = document.createElement('button');
commandMenuItem.textContent = '/newcommand';
commandMenuItem.addEventListener('click', () => {
  userInput.value = '/newcommand ';
  userInput.focus();
});
```

**4. Update Documentation:**
- Add to `HANDBOOK.md` command reference
- Add to `PROTOCOL.md` if part of core protocol
- Update `README.md` command overview
- Add examples to `FAQ.md`

**5. Write Tests:**
```javascript
// tests/commands.test.js
test('newcommand executes correctly', async () => {
  const result = await handleCommand('/newcommand arg', mockAppendMessage);
  expect(result).toBeDefined();
});
```

### Adding a New UI Component

**1. Create HTML Template:**
```html
<!-- index.html -->
<div id="newComponent" class="new-component hidden">
  <div class="new-component__header">
    <h3>Component Title</h3>
    <button class="new-component__close">&times;</button>
  </div>
  <div class="new-component__content">
    <!-- Content here -->
  </div>
</div>
```

**2. Add CSS:**
```css
/* style/components.css */
.new-component {
  position: fixed;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  background: var(--color-background);
  border-radius: 12px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
  z-index: 1000;
}

.new-component.hidden {
  display: none;
}

/* Dark mode */
.dark-mode .new-component {
  background: var(--color-background-dark);
}
```

**3. Add JavaScript Logic:**
```javascript
// src/chatbot/ui.js (or new module if complex)
export function showNewComponent() {
  const component = document.getElementById('newComponent');
  component.classList.remove('hidden');
}

export function hideNewComponent() {
  const component = document.getElementById('newComponent');
  component.classList.add('hidden');
}
```

**4. Wire Up Events:**
```javascript
// src/chatbot/chatbot.js
function setupEventListeners() {
  // ... existing listeners ...

  const closeButton = document.querySelector('.new-component__close');
  closeButton.addEventListener('click', hideNewComponent);
}
```

**5. Test:**
- Manual testing in browser
- Check dark mode appearance
- Verify mobile responsiveness
- Test keyboard accessibility (ESC to close, etc.)

### Modifying the AI Provider

**Current: Replicate (Llama 4 Maverick)**

**To switch AI provider:**

**1. Create new helper module:**
```javascript
// src/providerHelper.js (example for OpenAI)
export async function generateContent(messages) {
  const response = await fetch('https://api.openai.com/v1/chat/completions', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${process.env.OPENAI_API_KEY}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      model: 'gpt-4',
      messages: messages
    })
  });

  const data = await response.json();
  return {
    text: () => data.choices[0].message.content
  };
}
```

**2. Update imports:**
```javascript
// src/chatbot/core.js
// Change from:
import { generateContent } from '../replicateHelper.js';
// To:
import { generateContent } from '../providerHelper.js';
```

**3. Update server proxy (if needed):**
```javascript
// src/chatbot/server.js
// Update /api/replicate endpoint or create new endpoint
```

**4. Update environment variables:**
```bash
# .env
OPENAI_API_KEY=your_key_here
# Remove: REPLICATE_API_TOKEN
```

**5. Update documentation:**
- Update README.md with new provider info
- Update SETUP.md installation instructions
- Update HANDBOOK.md if costs/limits change

### Adding Tests

**1. Identify untested code:**
```bash
npx jest --coverage
# Look for files with low coverage
```

**2. Create test file:**
```javascript
// tests/newModule.test.js
import { functionToTest } from '../src/newModule.js';

describe('New Module', () => {
  test('should do expected behavior', () => {
    const result = functionToTest('input');
    expect(result).toBe('expected');
  });
});
```

**3. Run tests:**
```bash
npx jest tests/newModule.test.js
```

**4. Increase coverage:**
- Test edge cases (empty input, null, undefined)
- Test error paths
- Test async behavior
- Test state changes

---

## 9. Debugging & Troubleshooting

### Debug Logging

**Current Debug Logs:**
- 21 `[MARM DEBUG]` console.error statements
- Located in: replicateHelper.js, server.js, session.js, commands.js, voice.js

**Using Debug Logs:**
```javascript
// Always use [MARM DEBUG] prefix
console.error('[MARM DEBUG] Function called with:', args);

// Include context
console.error('[MARM DEBUG] Session not found for ID:', id);

// Include error details
console.error('[MARM DEBUG] API error:', error.name, error.message);
```

**Recommended: Add Debug Flag**
```javascript
// constants.js
export const DEBUG = process.env.DEBUG === 'true';

// Usage
import { DEBUG } from './constants.js';
if (DEBUG) {
  console.log('[MARM DEBUG] Debug info');
}
```

### Common Issues & Solutions

**1. "Empty response from Replicate API"**
- **Cause:** API returned null/undefined
- **Location:** replicateHelper.js:134
- **Solution:** Check API key, check Replicate status, verify model availability
- **Debug:** Enable debug logs, check network tab

**2. "Session not found"**
- **Cause:** localStorage cleared or corrupted
- **Location:** session.js:113
- **Solution:** Create new session with `/start marm`
- **Debug:** Check localStorage in DevTools, verify JSON structure

**3. "Notebook storage limit reached"**
- **Cause:** Total notebook size > 30,000 chars
- **Location:** notebook.js:47
- **Solution:** Delete some entries with `/notebook clear:`
- **Debug:** Check `notebookSize` in state

**4. "Speech synthesis error"**
- **Cause:** Browser doesn't support TTS or voices unavailable
- **Location:** voice.js:107
- **Solution:** Use Chrome/Edge, check voice availability
- **Debug:** Check `speechSynthesis.getVoices()` in console

**5. "CORS error when calling API"**
- **Cause:** CORS not properly configured on server
- **Location:** server.js:24-30
- **Solution:** Verify CORS middleware is active
- **Debug:** Check request headers in Network tab

### Browser DevTools

**Console:**
```javascript
// Check state
window.__MARM_STATE__ = getState();  // Add to chatbot.js for debugging

// Check sessions
const sessions = JSON.parse(localStorage.getItem('marm-sessions-v1'));
console.log(sessions);

// Check voices
console.log(speechSynthesis.getVoices());
```

**Network Tab:**
- Monitor `/api/replicate` calls
- Check request/response payloads
- Verify status codes (200, 401, 429, 500)
- Check response times

**Application Tab:**
- localStorage → `marm-sessions-v1`
- Check quota usage
- Clear storage if corrupted

**Performance Tab:**
- Check for memory leaks
- Monitor long tasks
- Verify cleanup functions work

### Testing Locally

**1. Start development server:**
```bash
cd webchat
npm start
```

**2. Open in browser:**
```
http://localhost:8080
```

**3. Enable browser console:**
- Chrome: F12 or Cmd+Option+I (Mac)
- Check for errors in Console tab

**4. Test core flows:**
- Send message (check response time)
- Activate MARM (`/start marm`)
- Create session (`/log session: Test`)
- Add notebook entry (`/notebook add: test value`)
- Save session (check localStorage)
- Reload page (verify session restored)

---

## 10. Integration Points

### API Endpoints

**Current Endpoints:**

**1. POST /api/replicate**
- **Purpose:** Proxy to Replicate API
- **Request:**
  ```json
  {
    "messages": [
      { "role": "user", "content": "message" }
    ]
  }
  ```
- **Response:**
  ```json
  {
    "reply": "AI response text"
  }
  ```
- **Errors:**
  - 400: Missing/invalid messages
  - 401: Invalid API key
  - 500: Server error

**2. GET /**
- **Purpose:** Serve static files (index.html, CSS, JS)
- **Cache:** `no-cache, no-store, must-revalidate`

### localStorage Schema

**Key:** `marm-sessions-v1`

**Value:**
```json
{
  "sessions": {
    "uuid-1": {
      "id": "uuid-1",
      "name": "Session Name",
      "history": [
        {
          "role": "user",
          "content": "message",
          "timestamp": 1234567890
        }
      ],
      "notebook": {
        "key1": {
          "key": "key1",
          "value": "value1",
          "size": 6
        }
      },
      "notebookSize": 6,
      "created": 1234567890,
      "lastModified": 1234567890
    }
  },
  "currentSessionId": "uuid-1"
}
```

### External Dependencies

**npm Packages:**
- `express` (5.1.0) - Web server
- `dotenv` (17.2.1) - Environment variables
- `multer` (2.0.2) - File uploads
- `node-fetch` (2.7.0) - HTTP client

**CDN Dependencies:**
- `marked.js` - Markdown rendering (loaded in index.html)

**Browser APIs:**
- `localStorage` - Session persistence
- `speechSynthesis` - Text-to-speech
- `fetch` - HTTP requests

### Environment Variables

**Required:**
- `REPLICATE_API_TOKEN` - Replicate API key

**Optional (not yet implemented):**
- `PORT` - Server port (default: 8080)
- `DEBUG` - Enable debug logging (true/false)
- `NODE_ENV` - Environment (production/development)

### File Upload Integration

**Supported Types:**
- Text: .txt, .md, .log
- Code: .js, .html, .css, .json, .py, .java, .cpp, .c, .h, .xml, .yaml, .yml, .ini, .cfg

**Integration:**
```javascript
// Client-side (chatbot.js)
fileInput.addEventListener('change', async (e) => {
  const file = e.target.files[0];
  const text = await file.text();

  // Send to AI with file context
  const message = `File: ${file.name}\n\n${text}`;
  handleUserInput(message);
});
```

### Third-Party Integration Opportunities

**1. MCP (Model Context Protocol):**
- Create MCP server that exposes MARM sessions
- Allow Claude Desktop to access MARM memory
- Status: Not yet implemented

**2. n8n Workflow:**
- Trigger on `/summary:` command
- Auto-save to Notion/Google Docs
- Status: Not yet implemented

**3. Browser Extension:**
- Inject MARM protocol into any LLM chat
- Sync sessions across providers
- Status: Not yet implemented

**4. API Client Libraries:**
- Python, TypeScript, Go clients
- Simplify integration into other apps
- Status: Not yet implemented

---

## Appendix A: Quick Reference

### Important File Locations

| Purpose | File Path |
|---------|-----------|
| Main entry | `webchat/index.html` |
| Server | `webchat/src/chatbot/server.js` |
| Message handler | `webchat/src/chatbot/core.js` |
| Command parser | `webchat/src/chatbot/commands.js` |
| State management | `webchat/src/chatbot/state.js` |
| Session logic | `webchat/src/logic/session.js` |
| Notebook logic | `webchat/src/logic/notebook.js` |
| XSS protection | `webchat/src/security/xssProtection.js` |
| API client | `webchat/src/replicateHelper.js` |
| Tests | `webchat/tests/*.test.js` |
| Configuration | `webchat/package.json` |

### Key Constants

```javascript
// Session limits
MAX_SESSION_LIMIT = 50
SESSION_EXPIRY_DAYS = 30
MAX_SESSION_SIZE = 35000  // chars

// Notebook limits
MAX_NOTEBOOK_ENTRIES = 30
MAX_NOTEBOOK_SIZE = 30000  // chars
MAX_ENTRY_SIZE = 2048      // chars
NOTEBOOK_RATE_LIMIT = 300  // ms

// Message limits
MAX_INPUT_LENGTH = 15000   // chars
RATE_LIMIT_MS = 1000       // ms between messages

// API configuration
SERVER_PORT = 8080
REPLICATE_MODEL = 'meta/llama-4-maverick-instruct'
API_TIMEOUT = 45000        // ms per attempt
MAX_RETRIES = 5
```

### Useful Commands

```bash
# Development
npm start              # Start server
npx jest               # Run tests
npx jest --coverage    # Coverage report
npx jest --watch       # Watch mode

# Debugging
node --inspect src/chatbot/server.js  # Debug server
npm run dev            # Development mode (same as start currently)

# Cleanup
rm -rf node_modules    # Remove dependencies
npm install            # Reinstall
```

### Browser Console Snippets

```javascript
// Check localStorage
JSON.parse(localStorage.getItem('marm-sessions-v1'))

// Check voices
speechSynthesis.getVoices()

// Clear sessions
localStorage.removeItem('marm-sessions-v1')
location.reload()

// Check state (if exposed)
window.__MARM_STATE__
```

---

## Appendix B: Architecture Decision Records

### ADR-001: ES6 Modules Over CommonJS

**Context:** Need module system for browser and Node.js

**Decision:** Use ES6 modules (`import`/`export`)

**Rationale:**
- Native browser support
- Better tree-shaking
- Cleaner syntax
- Future-proof

**Consequences:**
- Requires Babel for tests
- `package.json` must have `"type": "module"`

---

### ADR-002: Vanilla JS Over Framework

**Context:** Need frontend framework decision

**Decision:** Use vanilla JavaScript, no React/Vue/Angular

**Rationale:**
- Simpler dependency tree
- Faster page load
- Easier for contributors
- More control over DOM

**Consequences:**
- More boilerplate code
- Manual state management
- No virtual DOM optimizations

---

### ADR-003: localStorage Over Database

**Context:** Need persistence mechanism

**Decision:** Use browser localStorage

**Rationale:**
- Privacy-focused (no server storage)
- Simple implementation
- No database setup required
- Fast access

**Consequences:**
- Single-device only
- 5-10MB storage limit
- No sync across devices
- Vulnerable to browser clear

---

### ADR-004: Replicate API Over Self-Hosted

**Context:** Need AI provider

**Decision:** Use Replicate API (Llama 4 Maverick)

**Rationale:**
- 95% cost savings vs. premium providers
- 10M token context window
- No infrastructure management
- Easy model switching (1000+ models available)

**Consequences:**
- Requires API key
- Internet dependency
- Subject to rate limits
- $0.25 input + $0.95 output per million tokens

---

### ADR-005: Multi-Layer XSS Protection

**Context:** Need security against XSS attacks

**Decision:** Implement three-tier sanitization system

**Rationale:**
- Defense in depth
- Different use cases need different levels
- Whitelist approach for display

**Consequences:**
- Some legitimate HTML may be stripped
- Performance overhead (minimal)
- Need to maintain sanitization code

---

## Appendix C: Glossary

**MARM:** Memory Accurate Response Mode - the protocol name

**Session:** A conversation thread with history and notebook

**Notebook:** User-controlled knowledge library (key-value pairs)

**Context Injection:** Adding session history + notebook to system prompt

**Reseed Block:** Compiled session summary for pasting into new thread

**Deep Dive:** Enhanced accuracy mode (command: `/deep dive`)

**Protocol Toggle:** Switch between MARM mode and free conversation

**Glassmorphism:** UI design style with frosted glass effect

**Barrel Export:** Module that re-exports other modules (marmLogic.js)

**Trackable Function:** Timeout/interval/listener that can be cleaned up

**XSS:** Cross-Site Scripting attack

**CSP:** Content Security Policy

**TTS:** Text-to-Speech (voice synthesis)

**jsdom:** JavaScript DOM implementation for Node.js testing

**Render.com:** Hosting platform for production deployment

**Replicate:** AI model hosting service (current provider)

**Llama 4 Maverick:** Meta's 400B parameter LLM (current model)

---

## Appendix D: Contacts & Resources

### Project Links

- **Repository:** https://github.com/Lyellr88/MARM-Systems
- **Live Demo:** https://marm-systems-chatbot.onrender.com
- **Issues:** https://github.com/Lyellr88/MARM-Systems/issues
- **Discussions:** https://github.com/Lyellr88/MARM-Systems/discussions

### Documentation

- **README:** Project overview
- **HANDBOOK:** Complete user guide
- **PROTOCOL:** Protocol specification
- **SETUP:** Installation instructions
- **ROADMAP:** Future development plans
- **CHANGELOG:** Version history
- **UPDATES:** Current status report
- **CLAUDE:** This document

### Maintainer

- **Name:** Ryan Lyell
- **GitHub:** @Lyellr88
- **License:** MIT

### Contributing

See `CONTRIBUTING.md` for contribution guidelines.

---

**End of CLAUDE.md**

*This document should be updated whenever significant architectural changes are made to the codebase.*

**Last Updated:** 2025-11-17 by Claude (AI Assistant)
