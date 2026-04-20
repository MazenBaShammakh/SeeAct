# SeeAct Agent — Plain English Description

## How the Program Starts

When you run `main.py`, it sets the OpenAI API key, creates a `SeeActAgent` using GPT-4 Turbo, and then starts it. The agent runs in a loop: it looks at the current state of the browser, makes a prediction about what action to take, executes that action, and repeats until the task is done. Then it shuts down cleanly.

---

## Setting Up the Agent (`__init__`)

When the agent is created, it loads its configuration either from a TOML file or uses built-in defaults. The configuration covers things like where to save files, what website to start on, how many steps to allow, what AI model to use, and how the browser should behave (e.g., headless mode, viewport size, whether to record video).

It then sets up internal state: a flag to know when the task is complete, references to the browser page and context, the list of tasks to perform, and a folder to save results in (named with the current timestamp).

It defines the list of actions the agent is allowed to take — things like clicking, typing, scrolling, opening/closing tabs, navigating, and terminating. It also categorizes which actions need a target element and which need a typed value.

A logger is set up to write to both a file and the console. The AI engine (OpenAI, Gemini, or local Llama) is created based on the configured model name. Finally, the text prompts used to talk to the AI are initialized.

### Prompt Initialization

The prompts dictionary contains everything the AI needs to do its job: a system message explaining its role, a description of all allowed actions, step-by-step rules for decision-making, instructions for picking elements from a multiple-choice list, and format templates for the element, action, and value it should output. If using the pixel-based grounding strategy, a simpler combined prompt is used instead.

---

## Choosing the AI Engine (`engine_factory`)

The factory function reads the model name and returns the right engine:
- GPT-4 models → OpenAI engine (uses the `OPENAI_API_KEY`)
- Gemini models → Gemini engine (uses the `GEMINI_API_KEY`)
- LLaVA → Ollama engine (talks to a local server at port 11434)

If the model name is not recognized, it raises an error.

Each engine respects a rate limit — if requests are coming too fast, it waits before sending the next one. It talks to the AI by sending a list of messages (system role + user turns) and returns the text response.

---

## Starting the Browser (`start`)

The agent launches a Chromium browser using Playwright. It creates a browser context with a specific viewport and user agent string. It registers event handlers to track page navigations, tab closures, and crashes. A first blank tab is opened, which triggers these handlers.

If crawler mode is on, it starts recording browser traces (screenshots and DOM snapshots). Finally, it navigates the browser to the configured starting website.

### Event Handlers

- **Page opened**: attaches navigation/close/crash listeners to the new page, and optionally injects a JavaScript file that can draw colored bounding boxes around elements.
- **Navigation**: updates the agent's reference to the current page when the browser navigates.
- **Tab closed**: switches focus to another open tab, or opens a new Google tab if none are left.
- **Page crash**: reloads the crashed page.

---

## Making a Prediction (`predict`)

This is the core of each step. It does the following:

1. **Waits** for the page to finish loading.
2. **Finds all interactive elements** on the page — buttons, links, inputs, dropdowns, etc. — and sorts them by their position on screen (top to bottom, left to right). Each element gets a letter label (A, B, C... AA, AB...).
3. **In crawler mode**, it just picks a random link and returns immediately.
4. **Draws bounding boxes** around elements if using the visual SOM grounding strategy.
5. **Builds a prompt** describing the task, the history of actions taken so far, and the list of interactive elements.
6. **Takes a screenshot** of the current page.
7. **First AI call (Turn 0 — Action Generation)**: sends the system prompt, task description, history, and screenshot to the AI. The AI responds with its reasoning and a suggested element, action, and value.
8. **Second AI call (Turn 1 — Action Grounding)**: sends the Turn 0 output back along with the multiple-choice element list, asking the AI to pick the exact letter of the element it wants to act on, and confirm the action and value.
9. The chosen element letter is looked up in the element list to get the actual Playwright element reference.
10. The prediction (element, action, value, plus both AI outputs) is saved and returned.

For the pixel-based strategy, only one AI call is made, and coordinate-based clicking is used instead of selecting a labeled element.

### Finding Interactive Elements

The agent scans the page in two passes: first for standard tags (`a`, `button`, `input`, `select`, `textarea`), then for anything else that might be interactive. For each candidate element, it checks that the element is visible, not disabled, within the viewport, and large enough to interact with. It avoids duplicates by tracking center points already seen.

### Describing an Element

To describe an element to the AI, the agent tries several approaches in order: check if it's a dropdown (list the options), check if it has a typed value, read its text content, read its HTML attributes (like `aria-label`, `placeholder`, `alt`, `title`), and finally check its first child element's attributes. If none of these yield anything useful, the element is skipped.

### Building the Prompt

The prompt has two parts:
- **Query prompt**: tells the AI what task to complete, lists the actions taken so far, and gives it the decision-making rules.
- **Referring prompt**: gives the AI the multiple-choice list of elements and tells it to output an element letter, an action name, and a value.

---

## Executing an Action (`execute`)

After `predict` returns a prediction, `execute` carries it out:

1. If the prediction is empty, the task is marked complete.
2. If the action needs a target element but none was identified, the action is changed to `NONE` (a no-op).
3. The appropriate browser action is performed (see below).
4. The action is added to the history of taken actions.
5. The no-op counter is updated — if the agent keeps doing nothing, the task may stall.
6. In crawler mode, the browser trace is saved to disk after each action.

### Performing the Action

Each action maps to a specific Playwright (or keyboard) call:
- **CLICK / HOVER**: clicks or hovers over the element, or at pixel coordinates.
- **TYPE**: clears the field and types the value. For non-pixel mode, `fill()` is used.
- **SCROLL UP/DOWN**: scrolls the page by half the viewport height.
- **PRESS HOME/END/PAGEUP/PAGEDOWN**: sends the corresponding keyboard key.
- **NEW TAB / CLOSE TAB**: opens or closes a browser tab.
- **GO BACK / GO FORWARD**: navigates browser history.
- **GOTO**: navigates to the URL given in the value.
- **PRESS ENTER**: presses Enter on the focused element or globally.
- **SELECT**: fuzzy-matches the value string against the dropdown's option texts and selects the closest match.
- **TERMINATE**: sets the `complete_flag` to `True`, ending the loop.
- **NONE**: does nothing.
- **SAY / MEMORIZE**: logs the value to the history (useful for the AI to keep notes).

After the action, a human-readable description like `[button] Submit -> CLICK` is returned and appended to the action history.

---

## Stopping the Agent (`stop`)

When the loop ends, the agent closes the browser context and saves three files to the output folder:
- `all_predictions.json` — the full record of every prediction made.
- `result.json` — a summary with the task, starting website, number of steps, and action history.
- `config.toml` — the configuration used, with the API key removed for safety.

---

## Overall Data Flow

```
main.py
  └─ Create agent, configure engine and prompts

  └─ Start browser
       └─ Launch Chromium, set up page event handlers, navigate to website

  └─ Loop:
       └─ predict()
            ├─ Scan page for interactive elements
            ├─ Build prompt from task + history + elements
            ├─ Take screenshot
            ├─ AI Call 1: generate reasoning and candidate action
            └─ AI Call 2: ground action to a specific element

       └─ execute()
            └─ Run the browser action (click, type, scroll, etc.)

  └─ Stop: close browser, save results to disk
```
