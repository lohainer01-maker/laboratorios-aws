# Laboratórios AWS — Escola da Nuvem ☁️

Laboratórios práticos de AWS feitos no curso de Computação em Nuvem da Escola da Nuvem (AWS re/Start), em ambiente sandbox (Vocareum), na região **us-west-2**. Novembro de 2026.

## Arquitetura

```mermaid

[Diagrama animado da arquitetura AWS.html](https://github.com/user-attachments/files/36225938/Diagrama.animado.da.arquitetura.AWS.html)
<div style="box-sizing:border-box;width:100%;background:#ffffff;border-radius:8px;padding:8px;"><svg xmlns="http://www.w3.org/2000/svg" width="1400" height="780" viewBox="0 0 1400 780" style="width:100%;height:auto;display:block;">
  <defs>
    <pattern id="dots" width="18" height="18" patternUnits="userSpaceOnUse">
      <circle cx="2" cy="2" r="1.3" fill="#dcdcdc"/>
    </pattern>
    <marker id="arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="8" markerHeight="8" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="#111"/>
    </marker>
  </defs>
  <rect width="1400" height="780" fill="#ffffff"/>
  <text x="700" y="56" text-anchor="middle" font-family="Georgia, 'Times New Roman', serif" font-style="italic" font-size="36" fill="#222">Arquitetura dos Laboratórios AWS</text>
  <rect x="300" y="110" width="880" height="520" rx="10" fill="url(#dots)" fill-opacity="0.55" stroke="#9a9a9a" stroke-width="1.5"/>
  <rect x="300" y="110" width="880" height="520" rx="10" fill="none" stroke="#9a9a9a" stroke-width="1.5"/>
  <rect x="300" y="110" width="170" height="46" rx="8" fill="#111111"/>
  <text x="330" y="142" font-family="Arial, Helvetica, sans-serif" font-weight="bold" font-size="28" fill="#ffffff">aws</text>
  <path d="M 332 148 Q 352 158 372 146" stroke="#FF9900" stroke-width="2.5" fill="none" stroke-linecap="round"/>
  <path d="M 372 146 l -7 -1 M 372 146 l -1 7" stroke="#FF9900" stroke-width="2.5" fill="none" stroke-linecap="round"/>
  <text x="478" y="141" font-family="Arial, Helvetica, sans-serif" font-size="24" fill="#111111">AWS Cloud</text>
  <rect x="540" y="180" width="420" height="400" rx="10" fill="#eef6e6" stroke="#6fae5f" stroke-width="2"/>
  <text x="556" y="208" font-family="Arial, Helvetica, sans-serif" font-size="22" fill="#2e7d32">VPC</text>
  <rect x="580" y="240" width="260" height="300" rx="10" fill="#e2f0d9" stroke="#6fae5f" stroke-width="2"/>
  <rect x="596" y="256" width="30" height="30" rx="6" fill="#2e7d32"/>
  <g stroke="#ffffff" stroke-width="2.5" fill="none" stroke-linecap="round">
    <rect x="604" y="270" width="14" height="10" rx="2" fill="#ffffff" stroke="none"/>
    <path d="M 607 270 v -4 a 4 4 0 0 1 8 0 v 4"/>
  </g>
  <text x="636" y="277" font-family="Arial, Helvetica, sans-serif" font-size="21" fill="#111111">Public Subnet</text>
  <svg x="678" y="330" width="64" height="64" viewBox="0 0 80 80">
    <g stroke="none" stroke-width="1" fill="none" fill-rule="evenodd">
        <g fill="#ED7100"><rect x="0" y="0" width="80" height="80"></rect></g>
        <path d="M27,53 L52,53 L52,28 L27,28 L27,53 Z M54,28 L58,28 L58,30 L54,30 L54,34 L58,34 L58,36 L54,36 L54,39 L58,39 L58,41 L54,41 L54,45 L58,45 L58,47 L54,47 L54,51 L58,51 L58,53 L54,53 L54,53.136 C54,54.164 53.164,55 52.136,55 L52,55 L52,59 L50,59 L50,55 L46,55 L46,59 L44,59 L44,55 L41,55 L41,59 L39,59 L39,55 L35,55 L35,59 L33,59 L33,55 L29,55 L29,59 L27,59 L27,55 L26.864,55 C25.836,55 25,54.164 25,53.136 L25,53 L22,53 L22,51 L25,51 L25,47 L22,47 L22,45 L25,45 L25,41 L22,41 L22,39 L25,39 L25,36 L22,36 L22,34 L25,34 L25,30 L22,30 L22,28 L25,28 L25,27.864 C25,26.836 25.836,26 26.864,26 L27,26 L27,22 L29,22 L29,26 L33,26 L33,22 L35,22 L35,26 L39,26 L39,22 L41,22 L41,26 L44,26 L44,22 L46,22 L46,26 L50,26 L50,22 L52,22 L52,26 L52.136,26 C53.164,26 54,26.836 54,27.864 L54,28 Z M41,65.876 C41,65.944 40.944,66 40.876,66 L14.124,66 C14.056,66 14,65.944 14,65.876 L14,39.124 C14,39.056 14.056,39 14.124,39 L20,39 L20,37 L14.124,37 C12.953,37 12,37.953 12,39.124 L12,65.876 C12,67.047 12.953,68 14.124,68 L40.876,68 C42.047,68 43,67.047 43,65.876 L43,61 L41,61 L41,65.876 Z M68,14.124 L68,40.876 C68,42.047 67.047,43 65.876,43 L60,43 L60,41 L65.876,41 C65.944,41 66,40.944 66,40.876 L66,14.124 C66,14.056 65.944,14 65.876,14 L39.124,14 C39.056,14 39,14.056 39,14.124 L39,20 L37,20 L37,14.124 C37,12.953 37.953,12 39.124,12 L65.876,12 C67.047,12 68,12.953 68,14.124 L68,14.124 Z" fill="#FFFFFF"></path>
    </g>
</svg>
  <text x="710" y="424" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="21" fill="#111111">EC2 • Ubuntu</text>
  <svg x="1030" y="330" width="64" height="64" viewBox="0 0 80 80">
    <g stroke="none" stroke-width="1" fill="none" fill-rule="evenodd">
        <g fill="#7AA116"><rect x="0" y="0" width="80" height="80"></rect></g>
        <g transform="translate(12.999900, 11.999600)" fill="#FFFFFF">
            <path d="M47.836,30.893 L48.22,28.189 C51.761,30.31 51.807,31.186 51.8060132,31.21 C51.8,31.215 51.196,31.719 47.836,30.893 L47.836,30.893 Z M45.893,30.353 C39.773,28.501 31.25,24.591 27.801,22.961 C27.801,22.947 27.805,22.934 27.805,22.92 C27.805,21.595 26.727,20.517 25.401,20.517 C24.077,20.517 22.999,21.595 22.999,22.92 C22.999,24.245 24.077,25.323 25.401,25.323 C25.983,25.323 26.511,25.106 26.928,24.761 C30.986,26.682 39.443,30.535 45.608,32.355 L43.17,49.561 C43.163,49.608 43.16,49.655 43.16,49.702 C43.16,51.217 36.453,54 25.494,54 C14.419,54 7.641,51.217 7.641,49.702 C7.641,49.656 7.638,49.611 7.632,49.566 L2.538,12.359 C6.947,15.394 16.43,17 25.5,17 C34.556,17 44.023,15.4 48.441,12.374 L45.893,30.353 Z M2,8.478 C2.072,7.162 9.634,2 25.5,2 C41.364,2 48.927,7.161 49,8.478 L49,8.927 C48.13,11.878 38.33,15 25.5,15 C12.648,15 2.843,11.868 2,8.913 L2,8.478 Z M51,8.5 C51,5.035 41.066,0 25.5,0 C9.934,0 0,5.035 0,8.5 L0.094,9.254 L5.642,49.778 C5.775,54.31 17.861,56 25.494,56 C34.966,56 45.029,53.822 45.159,49.781 L47.555,32.884 C48.888,33.203 49.985,33.366 50.866,33.366 C52.049,33.366 52.849,33.077 53.334,32.499 C53.732,32.025 53.884,31.451 53.77,30.84 C53.511,29.456 51.868,27.964 48.522,26.055 L50.898,9.293 L51,8.5 Z"></path>
        </g>
    </g>
</svg>
  <text x="1062" y="312" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="21" fill="#111111">S3 • Site Estático</text>
  <g stroke="#111111" stroke-width="5" fill="none" stroke-linecap="round">
    <circle cx="150" cy="352" r="17"/>
    <path d="M 118 402 Q 150 372 182 402"/>
  </g>
  <text x="150" y="436" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="21" fill="#111111">Usuário</text>
  <line x1="196" y1="380" x2="668" y2="380" stroke="#111111" stroke-width="2.5" stroke-dasharray="10 8" marker-end="url(#arrow)">
    <animate attributeName="stroke-dashoffset" from="0" to="-36" dur="1s" repeatCount="indefinite"/>
  </line>
  <text x="420" y="352" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="22" fill="#111111">SSH • chave .pem</text>
  <path d="M 150 452 V 690 H 1062 V 400" stroke="#111111" stroke-width="2.5" stroke-dasharray="10 8" fill="none" marker-end="url(#arrow)">
    <animate attributeName="stroke-dashoffset" from="0" to="-36" dur="1s" repeatCount="indefinite"/>
  </path>
  <text x="600" y="676" text-anchor="middle" font-family="Arial, Helvetica, sans-serif" font-size="22" fill="#111111">HTTP</text>
</svg></div>


<script data-hatch-widget-state-persistence="1">(function() {
  var initialHydratedStateJson = null;
  var selector = "input, textarea, select, [data-hatch-state-key][aria-pressed]";
  var formStateKey = "__hatch_form_state";
  var ignoredInputTypes = {
    button: true,
    file: true,
    hidden: true,
    image: true,
    password: true,
    reset: true,
    submit: true
  };
  var widgetRootSelector = "[data-widget-root], [data-share-widget-root], .hatch-widget";
  var currentScript = document.currentScript;

  function isWidgetRoot(el) {
    return el && el.matches && el.matches(widgetRootSelector);
  }

  function findWidgetRoot() {
    var candidate = currentScript ? currentScript.parentElement : null;
    while (candidate && candidate !== document.documentElement) {
      if (isWidgetRoot(candidate)) {
        return candidate;
      }
      candidate = candidate.parentElement;
    }

    candidate = currentScript ? currentScript.previousElementSibling : null;
    while (candidate) {
      if (isWidgetRoot(candidate)) {
        return candidate;
      }
      candidate = candidate.previousElementSibling;
    }

    return document.getElementById("root") || document;
  }

  var widgetRoot = findWidgetRoot();

  function rootElement() {
    return widgetRoot;
  }

  function containsTarget(el) {
    var root = rootElement();
    return root === document || root === el || (root.contains && root.contains(el));
  }

  function inputType(el) {
    return String(el.getAttribute("type") || el.type || "text").toLowerCase();
  }

  function isAriaPressedControl(el) {
    return (
      el &&
      el.hasAttribute &&
      el.hasAttribute("data-hatch-state-key") &&
      el.hasAttribute("aria-pressed")
    );
  }

  function isPersistable(el) {
    if (!el || !el.tagName) {
      return false;
    }
    if (isAriaPressedControl(el)) {
      return true;
    }
    var tag = String(el.tagName).toLowerCase();
    if (tag === "input") {
      return !ignoredInputTypes[inputType(el)];
    }
    return tag === "textarea" || tag === "select";
  }

  function controls() {
    return Array.prototype.slice
      .call(rootElement().querySelectorAll(selector))
      .filter(isPersistable);
  }

  function controlKey(el, index) {
    var explicit =
      el.getAttribute("data-hatch-state-key") ||
      el.getAttribute("data-state-key") ||
      el.id;
    if (explicit) {
      return explicit;
    }
    var tag = String(el.tagName || "").toLowerCase();
    if (tag === "input") {
      var type = inputType(el);
      var name = el.getAttribute("name") || "";
      var value = el.getAttribute("value") || "";
      if (type === "radio" && name) {
        return "radio:" + name + ":" + (value || index);
      }
      if (type === "checkbox" && name) {
        return "checkbox:" + name + ":" + (value || "on") + ":" + index;
      }
    }
    var fallbackName = el.getAttribute("name");
    return fallbackName || tag + ":" + index;
  }

  function normalizeState(value) {
    if (!value || typeof value !== "object" || Array.isArray(value)) {
      return {};
    }
    return value;
  }

  function copyState(value) {
    try {
      return normalizeState(JSON.parse(JSON.stringify(normalizeState(value))));
    } catch (_) {
      return {};
    }
  }

  function hasStateFields(value) {
    return Object.keys(normalizeState(value)).length > 0;
  }

  function currentBridgeState() {
    return window.hatchWidget && typeof window.hatchWidget.getState === "function"
      ? normalizeState(window.hatchWidget.getState())
      : {};
  }

  function initialHydratedState() {
    if (typeof initialHydratedStateJson !== "string") {
      return null;
    }
    try {
      return normalizeState(JSON.parse(initialHydratedStateJson));
    } catch (_) {
      return {};
    }
  }

  function valueFor(el) {
    if (isAriaPressedControl(el)) {
      return { pressed: el.getAttribute("aria-pressed") === "true" };
    }
    var tag = String(el.tagName || "").toLowerCase();
    if (tag === "input") {
      var type = inputType(el);
      if (type === "checkbox" || type === "radio") {
        return { checked: el.checked === true };
      }
    }
    if (tag === "select" && el.multiple) {
      return {
        value: Array.prototype.slice
          .call(el.options || [])
          .filter(function(option) {
            return option.selected;
          })
          .map(function(option) {
            return option.value;
          })
      };
    }
    return { value: String(el.value || "") };
  }

  function applyValue(el, saved) {
    if (!saved || typeof saved !== "object") {
      return;
    }
    if (isAriaPressedControl(el)) {
      el.setAttribute("aria-pressed", saved.pressed === true ? "true" : "false");
      return;
    }
    var tag = String(el.tagName || "").toLowerCase();
    if (tag === "input") {
      var type = inputType(el);
      if (type === "checkbox" || type === "radio") {
        el.checked = saved.checked === true;
        return;
      }
    }
    if (tag === "select" && el.multiple && Array.isArray(saved.value)) {
      var selected = {};
      saved.value.forEach(function(value) {
        selected[String(value)] = true;
      });
      Array.prototype.slice.call(el.options || []).forEach(function(option) {
        option.selected = selected[String(option.value)] === true;
      });
      return;
    }
    if (typeof saved.value === "string" && "value" in el) {
      el.value = saved.value;
    }
  }

  function formState(state) {
    var nested = normalizeState(state[formStateKey]);
    return Object.keys(nested).length > 0 || state[formStateKey]
      ? nested
      : state;
  }

  function restore(state) {
    var savedControls = formState(normalizeState(state));
    controls().forEach(function(el, index) {
      applyValue(el, savedControls[controlKey(el, index)]);
    });
  }

  function postState(state) {
    if (
      !window.hatchWidget ||
      typeof window.hatchWidget.setState !== "function"
    ) {
      return;
    }
    window.hatchWidget.setState(state);
  }

  function save() {
    var savedControls = {};
    controls().forEach(function(el, index) {
      savedControls[controlKey(el, index)] = valueFor(el);
    });
    var bridgeState = currentBridgeState();
    if (hasStateFields(bridgeState)) {
      lastKnownState = copyState(bridgeState);
    }
    var state = copyState(lastKnownState);
    state[formStateKey] = savedControls;
    lastKnownState = copyState(state);
    postState(state);
  }

  function persistableTarget(target) {
    if (!target || !target.matches) {
      return null;
    }
    if (!containsTarget(target)) {
      return null;
    }
    if (target.matches(selector) && isPersistable(target)) {
      return target;
    }
    if (target.closest) {
      var closest = target.closest(selector);
      if (closest && containsTarget(closest) && isPersistable(closest)) {
        return closest;
      }
    }
    return null;
  }

  function onControlChange(event) {
    if (persistableTarget(event.target)) {
      save();
    }
  }

  function onWidgetState(event) {
    var detail = event && event.detail;
    var incomingState = normalizeState(detail && detail.state);
    if (
      hasStateFields(incomingState) ||
      !rejectNextEmptyHostState ||
      !hasStateFields(lastKnownState)
    ) {
      lastKnownState = copyState(incomingState);
    }
    rejectNextEmptyHostState = false;
    restore(lastKnownState);
  }

  var previous = window.__hatchWidgetStatePersistence;
  if (previous && typeof previous.destroy === "function") {
    previous.destroy();
  }

  var initialState = initialHydratedState();
  var bridgeInitialState = currentBridgeState();
  var lastKnownState = hasStateFields(bridgeInitialState)
    ? copyState(bridgeInitialState)
    : copyState(initialState || bridgeInitialState);
  var rejectNextEmptyHostState = hasStateFields(lastKnownState);

  var eventRoot = rootElement();
  eventRoot.addEventListener("input", onControlChange, true);
  eventRoot.addEventListener("change", onControlChange, true);
  eventRoot.addEventListener("click", onControlChange, false);
  window.addEventListener("hatch-widget-state", onWidgetState);
  window.__hatchWidgetStatePersistence = {
    destroy: function() {
      eventRoot.removeEventListener("input", onControlChange, true);
      eventRoot.removeEventListener("change", onControlChange, true);
      eventRoot.removeEventListener("click", onControlChange, false);
      window.removeEventListener("hatch-widget-state", onWidgetState);
    }
  };

  restore(lastKnownState);
})();</script>
