# Eclipse specification

This document defines Eclipse’s intended behavior. The [README](README.md) is the consumer guide, and the [browser tests](tests/README.md) verify the contract against the built component.

## Scope

`<ce-eclipse>` uses a native single selection control to preview and apply color themes to its document. A theme is one class token on that document’s `<html>` element. The consumer supplies the CSS that gives each class meaning. Eclipse does not choose a theme from system preferences, persist a selection across page loads, or synchronize themes between documents.

## Theme configuration

- Before the first render, assign an array to the `themes` property or pass a JSON array in the `themes` attribute. The array has at least two entries, in display order.
- Each entry has a string `label` and a string `className`. The picker renders `label` as text. The `className` is used verbatim as the option value and as a class token on `<html>`. It must be nonempty, unique within the list, and free of HTML whitespace (space, tab, line feed, form feed, and carriage return). Labels may repeat, and class tokens may contain Unicode characters and underscores.
- The instance captures its list on first render. Later assignment, attribute changes, or mutation of the original array or its entries do not change the picker, even after reconnection. To change the list, replace the instance.
- An invalid list or invalid JSON is a configuration error. The initial update fails with a `TypeError` before rendering a usable picker or changing the document’s classes.

When no custom list is supplied, the options are:

| Label | Class |
| --- | --- |
| Darkest | `darkest` |
| Darker | `darker` |
| Dark | `dark` |
| Light | `light` |
| Lighter | `lighter` |
| Lightest | `lightest` |

**Rationale:** Explicit class tokens let consumers translate or reorder labels without changing CSS or risking collisions from slug conversion. A fixed list keeps each option’s identity stable throughout selection and preview. The preview preference is independent of that list because users may change it while the picker is in use.

## Document ownership and initial state

Only one `<ce-eclipse>` instance may control a document at a time. A second connection raises a lifecycle error, even if either instance is inside a shadow root. The browser may leave the rejected element in the DOM; it cannot change the document’s theme or release another instance’s ownership. Detached instances do not compete for ownership, and iframe documents have independent pickers.

On first render and on reconnection, Eclipse determines the initial state from the classes already on `<html>`:

| Configured classes present | Required behavior |
| --- | --- |
| Exactly one | Select the matching option and treat its class as the committed theme. |
| None | Display the first option and leave the document unthemed. Opening and dismissing the picker without selecting a theme does not commit one. |
| More than one | Report a configuration error and leave the classes unchanged. An initial update fails before rendering the picker; a rejected reconnection cannot control the theme. |

The consumer sets any initial theme before the first render, including the site’s default theme. While Eclipse controls the document, consumers must not rely on direct edits to configured theme classes to update the picker. Eclipse preserves unrelated classes on `<html>` throughout initialization, selection, preview, and cleanup.

Removing the active instance ends any preview, leaves its committed theme applied (or leaves the document unthemed if it had none), and releases ownership. A replacement uses its own configuration. An original instance that reconnects uses its existing list and resynchronizes with the current document classes instead of reapplying its old selection.

**Rationale:** The class list is shared state, so competing pickers could overwrite each other’s choices or restore stale previews. Reading the initial class from the document lets the consumer style the page before the component loads and avoids a separate default theme setting. Rejecting multiple matches avoids choosing a theme based on option order or the CSS cascade.

## Selection and preview

- A native selection change commits the option’s class. Explicitly activating an already displayed first option also commits it when the document has no committed theme, even if the native selection value does not change. Opening the picker alone does not commit a theme.
- With previews enabled, hovering or focusing an option temporarily applies its class without changing the selected value or the committed theme. Moving among options can replace one preview with another.
- Leaving the picker with the pointer, moving focus out of its options, or pressing Escape ends the preview and restores the committed theme, including the absence of a theme. Committing a selection makes it the baseline for later previews.
- `disablePreview` is a reactive Boolean property and defaults to `false`. The `disable-preview` attribute is read by presence: adding it sets the property to `true` regardless of the attribute value, including `"false"`; removing it sets the property to `false`. Assigning the property directly does not rewrite the attribute. Disabling previews restores the committed state when the update is applied. Selection remains available with previews disabled.
- Previews depend on the hover and focus events exposed by a browser’s customizable select. Eclipse follows the browser’s native selection behavior. If arrow keys focus an option without selecting it, that focus can preview the option. If arrow keys change the actual selection, Eclipse commits it; Escape does not undo the commit. Native selection changes still apply themes when option previews are unavailable.

**Rationale:** Keeping committed and temporarily displayed themes separate lets users explore options without losing their choice. Letting the native picker decide when a selection occurs preserves its keyboard interaction across browsers.

## Label and styling

- The consumer provides nonempty label content in the default slot. Eclipse supplies no default wording. Text and markup in the slot provide the accessible name for the native picker through its associated label. The picker is reachable by Tab, and activating the label focuses it.
- The consumer can style the custom element and the slotted content with ordinary CSS. Eclipse exposes these stable shadow parts for styling its internals:

  | Part | Element |
  | --- | --- |
  | `label` | The label that contains the slot |
  | `select` | The native picker control |
  | `option` | Each theme option |

- Where the browser supports them, the native `::picker(select)` and `::picker-icon` pseudo-elements remain available through the `select` part, and `::checkmark` through the `option` part. Private shadow markup and IDs are not styling hooks.

**Rationale:** A component-owned label can associate with the internal select within the same shadow tree while letting the consumer choose its wording, markup, and language. CSS parts let consumers use their own stylesheets without depending on the component’s internal structure.

## Build and demo

- `npm run build` produces `dist/eclipse.js`, a browser ES module that registers `<ce-eclipse>` when imported. Lit remains an external peer dependency. Consumers can resolve it through their bundler or provide an import map for browser use without a bundler.
- The public GitHub Pages demo shows the picker applying and previewing consumer styles. The [Pages workflow](.github/workflows/pages.yml) builds the bundle from the same revision as the demo and publishes both with the Lit modules they need. The demo must load from the site’s project subpath using relative asset URLs. Generated output is not committed.

**Rationale:** An external Lit dependency lets several components share one copy. Building the demo as part of deployment keeps its example and the bundle it runs in sync.

## Verification

The browser suite covers valid and invalid configuration, initial class handling, pointer and keyboard selection, preview and restoration, lifecycle and document isolation, accessible labeling, and CSS parts. Run it against Chromium, Firefox, and WebKit with `npm test`. The [test guide](tests/README.md) records browser setup and observed engine differences; the requirement is to preserve native behavior as engines evolve.
