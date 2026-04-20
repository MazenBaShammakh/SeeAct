# SeeAct `main.py` — Detailed Pseudocode

## Top-Level Entry Point (`main.py`)

```
PROGRAM seeact_main:
    SET env["OPENAI_API_KEY"] = "<api_key>"

    ASYNC FUNCTION run_agent():
        agent = SeeActAgent(model="gpt-4-turbo")
        AWAIT agent.start()
        WHILE NOT agent.complete_flag:
            prediction_dict = AWAIT agent.predict()
            AWAIT agent.execute(prediction_dict)
        AWAIT agent.stop()

    RUN asyncio.run(run_agent())
```

---

## `SeeActAgent.__init__(config_path, model, ...)`

```
FUNCTION __init__(...):
    IF config_path is provided:
        config = toml.load(config_path)
    ELSE:
        config = {
            "basic":  { save_file_dir, default_task, default_website,
                        crawler_mode, crawler_max_steps }
            "agent":  { input_info, grounding_strategy, max_auto_op,
                        max_continuous_no_op, highlight }
            "openai": { rate_limit, model, temperature }
        }
    config["browser"] = { headless, args, browser_app, persistant,
                          save_video, viewport, tracing, trace }

    self.config         = config
    self.complete_flag  = False
    self.session_control = { active_page: None, context: None, browser: None }
    self.tasks          = [config.basic.default_task]
    self.main_path      = save_file_dir / "<YYYYMMDD_HHMMSS>/"
    CREATE DIR self.main_path

    self.action_space   = [CLICK, PRESS ENTER, HOVER, SCROLL UP/DOWN,
                           NEW TAB, CLOSE TAB, GO BACK/FORWARD,
                           TERMINATE, SELECT, TYPE, GOTO, MEMORIZE]
    self.no_value_op    = [actions that take no value argument]
    self.with_value_op  = [SELECT, TYPE, GOTO, MEMORIZE, SAY]
    self.no_element_op  = [actions that need no target element]

    self.logger = _setup_logger()        // logs to file + console
    self.engine = engine_factory(        // see Engine section
                    model=config.openai.model,
                    rate_limit=...,
                    temperature=...)

    IF grounding_strategy == "pixel_2_stage":
        self.prompts = _initialize_prompts_pure_vision()
    self.prompts = _initialize_prompts()  // always overwrites above

    self.time_step         = 0
    self.valid_op          = 0
    self.continuous_no_op  = 0
    self.predictions       = []
    self.visited_links     = []
    self._page             = None
```

### `_initialize_prompts()` → dict

```
RETURNS {
    system_prompt:           "You are assisting humans doing web navigation..."
    action_space:            full text of all allowed actions + descriptions
    question_description:    step-by-step rules for the LMM (12 rules)
    referring_description:   multichoice grounding instructions
    element_format:          "ELEMENT: <uppercase letter>"
    action_format:           "ACTION: Choose an action from allowed actions."
    value_format:            "VALUE: ..."
}
```

### `_initialize_prompts_pure_vision()` → dict  *(pixel_2_stage only)*

```
RETURNS {
    system_prompt:        same as above
    question_description: combined rules + full action list in one block
    // No separate action_space, referring_description, element_format,
    // action_format, value_format keys
}
```

---

## `engine_factory(model, rate_limit, temperature, ...)` → Engine

```
FUNCTION engine_factory(model, ...):
    model = model.lower()
    IF model IN [gpt-4-vision-preview, gpt-4-turbo, gpt-4o, gpt-4o-mini]:
        load OPENAI_API_KEY from env / .env
        RETURN OpenAIEngine(model, ...)
    ELIF model IN [gemini-1.5-pro-latest, gemini-1.5-flash]:
        load GEMINI_API_KEY from env / .env
        RETURN GeminiEngine(model="gemini/<model>", ...)
    ELIF model == "llava":
        RETURN OllamaEngine(model="llava", ...)
    ELSE:
        RAISE Exception("Unsupported model")
```

### `Engine` (base class)

```
FIELDS:
    stop              = ["\n\n"]
    temperature       = <from config>
    model             = <from config>
    request_interval  = 0  OR  60 / rate_limit
    next_avil_time    = [0]     // per time-slot rate-limit tracking
    current_key_idx   = 0
```

### `OpenAIEngine.generate(prompt, image_path, turn_number, ouput_0)`

```
FUNCTION generate(prompt, image_path, turn_number, ouput_0=None):
    // Rate-limit enforcement:
    IF request_interval > 0 AND now < next_avil_time:
        SLEEP(next_avil_time - now)

    [prompt0, prompt1, prompt2] = prompt   // unpack 3-part list

    base64_image = base64_encode(image_path)

    IF turn_number == 0:
        messages = [
            { role: "system",    content: prompt0 },
            { role: "user",      content: [text=prompt1, image=base64_image] }
        ]
    ELIF turn_number == 1:
        messages = [
            { role: "system",    content: prompt0 },
            { role: "user",      content: [text=prompt1, image=base64_image] },
            { role: "assistant", content: output0 },
            { role: "user",      content: prompt2 }
        ]

    response = litellm.completion(model, messages, max_tokens=4096, ...)
    RETURN response.choices[0].message.content

// GeminiEngine.generate: identical structure, uses image_path URL directly
// OllamaEngine.generate: identical structure, uses local HTTP POST to
//                        http://localhost:11434/api/chat
```

---

## `SeeActAgent.start(headless, args, website)`

```
ASYNC FUNCTION start():
    self.playwright = async_playwright().start()

    // Launch Chromium browser
    browser = playwright.chromium.launch(headless=headless, args=args)
    self.session_control['browser'] = browser

    // Create browser context (viewport, user-agent, no tracing by default)
    context = browser.new_context(viewport=viewport, user_agent=<UA string>)
    self.session_control['context'] = context

    // Register page-open handler
    context.on("page", page_on_open_handler)
    // Opens a first blank page → triggers page_on_open_handler
    context.new_page()

    IF crawler_mode:
        context.tracing.start(screenshots=True, snapshots=True)

    AWAIT page.goto(default_website, wait_until="load")
```

### Event Handlers

```
page_on_open_handler(page):
    page.on("framenavigated", page_on_navigation_handler)
    page.on("close",          page_on_close_handler)
    page.on("crash",          page_on_crash_handler)
    self.page = page
    IF grounding_strategy == "text_choice_som":
        INJECT mark_page.js into page   // sets up window.som.drawBoxes()

page_on_navigation_handler(frame):
    self.page = frame.page              // track active page on navigation

page_on_close_handler():
    IF context has other pages:
        self.page = context.pages[-1]   // switch to last open tab
    ELSE:
        self.page = context.new_page()
        page.goto("https://www.google.com/")

page_on_crash_handler(page):
    page.reload()
```

---

## `SeeActAgent.predict()` → prediction_dict

```
ASYNC FUNCTION predict():
    self.time_step += 1
    AWAIT page.wait_for_load_state('load')

    // ── 1. Collect interactive elements ──────────────────────────────────
    elements = AWAIT get_interactive_elements_with_playwright(page, viewport)
    // (see sub-section below)

    elements = SORT elements by (center_y, center_x)
    elements = ADD idx and option fields (A, B, C, ... AA, AB, ...)

    // ── 2. Crawler mode shortcut ─────────────────────────────────────────
    IF crawler_mode:
        IF time_step > crawler_max_steps:
            self.complete_flag = True; RETURN None
        links = [el for el if el.tag_with_role == 'a']
        random_link = get_random_link(links)  // random.choice, removes chosen
        prediction = { action: "CLICK", element: random_link, value: "None" }
        AWAIT take_screenshot()
        AWAIT start_playwright_tracing()
        RETURN prediction

    // ── 3. Draw SOM bounding boxes (text_choice_som strategy) ────────────
    IF grounding_strategy == "text_choice_som":
        INJECT mark_page.js; CALL unmarkPage(); CALL drawBoxes(elements)

    // ── 4. Build prompt ──────────────────────────────────────────────────
    choices = format_choices(elements)
    //  → for each element: "<center_point> <tag_with_role> description </tag>"
    options = format_options(choices)
    //  → "A. <elem>\nB. <elem>\n... Z. None of the above.\n"
    prompt  = generate_prompt(task, taken_actions, choices)
    //  → [system_prompt_text, query_text, referring_text]  (3-part list)

    // ── 5. Take screenshot ───────────────────────────────────────────────
    AWAIT page.screenshot(path=screenshots/screen_<t>.png)

    // ── 6. Turn 0 — Action Generation ───────────────────────────────────
    output0 = engine.generate(prompt, screenshot_path, turn_number=0)
    //  LMM sees: system prompt + task + history + screenshot
    //  LMM outputs: reasoning + proposed ELEMENT / ACTION / VALUE

    // ── 7. Turn 1 — Action Grounding ─────────────────────────────────────
    IF grounding_strategy == "pixel_2_stage":
        (pred_element_label, pred_action, pred_value) =
            postprocess_action_lmm_pixel(output0)
        //  regex-extracts ELEMENT (free text), ACTION, VALUE
        pred_element   = pred_element_label   // description string
        pred_coordinate = None                // filled by external visual model
        prediction = { action_generation: output0,
                       action_grounding:  output0,
                       element: None,  action: pred_action,
                       value: pred_value,  coordinates: None,
                       description: pred_element_label }
    ELSE:
        output1 = engine.generate(prompt, screenshot_path,
                                  turn_number=1, ouput_0=output0)
        //  LMM sees: turn-0 context + multichoice element list
        //  LMM outputs: chosen letter + ACTION + VALUE
        (pred_element_label, pred_action, pred_value) =
            postprocess_action_lmm(output1)
        //  regex-extracts ELEMENT letter, ACTION keyword, VALUE string
        element_id   = get_index_from_option_name(pred_element_label)
        pred_element = elements[element_id]  OR None if out of range
        prediction = { action_generation: output0,
                       action_grounding:  output1,
                       element: pred_element,
                       action: pred_action,  value: pred_value }

    self.predictions.append(prediction)
    RETURN prediction
```

### `get_interactive_elements_with_playwright(page, viewport)` → list

```
ASYNC FUNCTION get_interactive_elements_with_playwright(page, viewport):
    seen = SET()

    // Pass 1: standard interactive tags
    FOR selector IN [a, button, input, select, textarea]:
        FOR each element matching selector:
            data = AWAIT get_element_data(element, selector, viewport)
            IF data AND data.center_point NOT IN seen:
                seen.add(data.center_point)
                interactive_elements.append(data)

    // Pass 2: wildcard (*) catches remaining interactive elements
    FOR each element matching "*":
        data = AWAIT get_element_data(element, "*", viewport, seen)
        IF data AND data.center_point NOT IN seen:
            seen.add(data.center_point)
            interactive_elements.append(data)

    RETURN interactive_elements
```

### `get_element_data(element, tag_name, viewport, seen)` → dict | None

```
ASYNC FUNCTION get_element_data(element, tag_name, viewport, seen):
    IF element.is_hidden OR element.is_disabled: RETURN None

    rect = element.bounding_box()
    IF rect out of viewport bounds OR dimensions <= 4px: RETURN None

    center_point = (rect.cx / viewport.width, rect.cy / viewport.height)
    IF center_point IN seen: RETURN None

    real_tag = element.tagName.toLowerCase()
    IF real_tag IN text-only tags [p, h1-h6, div, span, ...]: RETURN None

    role  = element.getAttribute("role")
    type_ = element.getAttribute("type")
    description = AWAIT get_element_description(element, real_tag, role, type_)
    IF description is None: RETURN None

    RETURN {
        center_point, description,
        tag_with_role: "<tag> role=... type=...",
        box_raw: [x, y, w, h],
        box:     [x1, y1, x2, y2],
        selector: element,   // Playwright Locator
        tag: real_tag
    }
```

### `get_element_description(element, tag, role, type_)` → str | None

```
ASYNC FUNCTION get_element_description(element, tag, role, type_):
    // 1. Parent node text
    parent_text = element.locator("xpath=..").inner_text()

    // 2. Select element: list currently selected + all options
    IF tag == "select":
        selected = element.evaluate("select.options[selectedIndex].textContent")
        all_opts = element.evaluate("Array.from(select.options).map(o=>o.text)")
        RETURN "Selected Options: <selected> - Options: <all_opts>"

    // 3. Input/textarea: capture current value
    IF tag IN [input, textarea] AND type NOT in [submit,reset,checkbox,...]:
        input_value = "input value=\"<element.input_value()>\" "

    // 4. Text content (<=80 chars preferred, inner_text fallback for longer)
    text = element.text_content()
    IF text:
        IF len(text) > 80: use element.inner_text()
        RETURN input_value + text

    // 5. Salient HTML attributes
    FOR attr IN [alt, aria-label, placeholder, title, value, ...]:
        text += attr="<value>"
    IF text: RETURN input_value + parent_text + text

    // 6. First child node attributes (fallback)
    first_child = element.locator("xpath=./child::*[1]")
    FOR attr IN salient_attributes:
        text += attr="<value>"
    IF text: RETURN input_value + parent_text + text

    RETURN None
```

### `generate_prompt(task, taken_actions, choices)` → list[str, str, str]

```
FUNCTION generate_prompt(task, taken_actions, choices):
    IF grounding_strategy == "pixel_2_stage":
        [sys, query] = generate_new_query_prompt(
            system_prompt, task, taken_actions, question_description)
        RETURN [sys, query]   // 2-part; no referring turn

    ELSE:
        [sys, query] = generate_new_query_prompt(
            system_prompt + "\n" + action_space,
            task, taken_actions, question_description)
        referring = generate_new_referring_prompt(
            referring_description, element_format,
            action_format, value_format, choices)
        RETURN [sys, query, referring]   // 3-part

// generate_new_query_prompt:
//   sys_role   = system_prompt
//   query_text = "You are asked to complete: <task>\n\n
//                 Previous Actions:\n<each action>\n\n
//                 <question_description>"
//   RETURN [sys_role, query_text]

// generate_new_referring_prompt:
//   text  = referring_description + "\n\n"
//   text += format_options(choices)
//          -> "A. ...\nB. ...\n...\nZ. None of the above.\n\n"
//   text += element_format + "\n\n"
//   text += action_format  + "\n\n"
//   text += value_format
//   RETURN text
```

---

## `SeeActAgent.execute(prediction_dict)`

```
ASYNC FUNCTION execute(prediction_dict):
    IF prediction_dict is None:
        self.complete_flag = True; RETURN

    IF grounding_strategy == "text_choice_som":
        CALL page.evaluate("unmarkPage()")   // clear visual marks

    pred_element     = prediction_dict["element"]
    pred_action      = prediction_dict["action"]
    pred_value       = prediction_dict["value"]
    pred_coordinate  = prediction_dict.get("coordinates")
    pred_description = prediction_dict.get("description")

    IF action requires element BUT pred_element is None:
        pred_action = "NONE"

    new_action = AWAIT perform_action(pred_element, pred_action,
                                      pred_value, pred_coordinate,
                                      pred_description)
    self.taken_actions.append(new_action)

    IF pred_action != "NONE":
        self.valid_op += 1
        self.continuous_no_op = 0
    ELSE:
        self.continuous_no_op += 1

    IF crawler_mode:
        AWAIT stop_playwright_tracing()
        AWAIT save_traces()   // DOM tree + Accessibility tree to disk
```

### `perform_action(target_element, action_name, value, coords, repr)`

```
ASYNC FUNCTION perform_action(...):
    selector = target_element['selector']  OR  "pixel_coordinates"

    SWITCH action_name:
        CLICK:
            IF pixel: page.mouse.click(coords.x, coords.y)
            ELSE:     selector.click(timeout=2000)

        HOVER:
            IF pixel: page.mouse.hover(coords.x, coords.y)
            ELSE:     selector.hover(timeout=2000)

        TYPE:
            IF pixel:
                page.mouse.click(coords.x, coords.y)
                keyboard.press("Control+A"); keyboard.press("Backspace")
                keyboard.type(value)
            ELSE:
                selector.fill(value)  // called twice (apparent redundancy)

        SCROLL UP:   page.evaluate("window.scrollBy(0, -viewport.height/2)")
        SCROLL DOWN: page.evaluate("window.scrollBy(0, +viewport.height/2)")
        PRESS HOME:  keyboard.press('Home')
        PRESS END:   keyboard.press('End')
        PRESS PAGEUP:   keyboard.press('PageUp')
        PRESS PAGEDOWN: keyboard.press('PageDown')

        NEW TAB:   context.new_page()
        CLOSE TAB: page.close()
        GO BACK:   page.go_back()
        GO FORWARD: page.go_forward()
        GOTO:      page.goto(value)

        PRESS ENTER:
            IF selector exists: selector.press('Enter')
            ELSE:               keyboard.press('Enter')

        SELECT:    select_option(selector, value)
        //  -> fuzzy-match value against all <option> texts (SequenceMatcher)
        //  -> select_option(best_match_index)

        TERMINATE: self.complete_flag = True
        NONE:      (skip)
        SAY:       log(value)
        MEMORIZE:  log(value)  // kept in taken_actions for context

    // Build new_action string for history
    IF action has no element: new_action = action_name
    ELSE: new_action = "[tag_with_role] description -> ACTION: value"
    RETURN new_action
```

---

## `SeeActAgent.stop()`

```
ASYNC FUNCTION stop():
    AWAIT context.close()

    final_json = {
        task:           self.tasks,
        website:        default_website,
        num_step:       len(taken_actions),
        action_history: taken_actions
    }

    WRITE all_predictions.json   // full prediction dicts (Locators serialized as str)
    WRITE result.json            // final_json summary
    WRITE config.toml            // config with API key redacted

    log("Agent stopped.")
```

---

## Data Flow Summary

```
main.py
  └─ SeeActAgent.__init__
       ├─ engine_factory()  →  OpenAIEngine / GeminiEngine / OllamaEngine
       └─ _initialize_prompts()

  └─ agent.start()
       ├─ normal_launch_async()       → Chromium browser
       ├─ normal_new_context_async()  → Browser context
       └─ page_on_open_handler()      → inject mark_page.js

  └─ LOOP: agent.predict()
       ├─ get_interactive_elements_with_playwright()
       │    └─ get_element_data()
       │         └─ get_element_description()
       ├─ format_choices()            → human-readable element strings
       ├─ generate_prompt()
       │    ├─ generate_new_query_prompt()    → [sys, query]
       │    └─ generate_new_referring_prompt()
       │         └─ format_options()          → "A. ...\nB. ..."
       ├─ engine.generate(turn=0)    → action_generation (LMM reasoning)
       └─ engine.generate(turn=1)    → action_grounding  (LMM element pick)
            └─ postprocess_action_lmm()  → (element_label, action, value)

  └─ LOOP: agent.execute(prediction_dict)
       └─ perform_action()
            └─ select_option()  (for SELECT actions)

  └─ agent.stop()
       └─ saveconfig()
```
