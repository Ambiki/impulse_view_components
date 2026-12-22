# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [Unreleased]

## [0.11.2] - 2026-12-22

### Changed

- `<awc-popover>`'s title is medium weight, `--awc-font-size-3` on a 20px line, and no longer takes the header's font. The header's text color comes from `--awc-popover-header-text` ([#468](https://github.com/Ambiki/impulse_view_components/pull/468))

### Fixed

- Fixed white lines between days in `<awc-week-calendar>`'s week band when the page is scaled or zoomed ([#474](https://github.com/Ambiki/impulse_view_components/pull/474))
- Fixed `<awc-dialog>`'s title sitting 2px below its close button, which made the header 4px taller ([#469](https://github.com/Ambiki/impulse_view_components/pull/469))

## [0.11.1] - 2026-11-16

### Fixed

- Fixed `<awc-popover>`'s close button dropping into the body when the title fills its first line ([#465](https://github.com/Ambiki/impulse_view_components/pull/465))

## [0.11.0] - 2026-11-16

### Added

- `selection` on `<awc-autocomplete>`, which gives each selected value with its text ([#463](https://github.com/Ambiki/impulse_view_components/pull/463))
- `setOptions` and `addOption` on a local `<awc-autocomplete>`, which build options and groups from templates its component renders ([#459](https://github.com/Ambiki/impulse_view_components/pull/459))
- `cycle`, `debounce` and `scrollLock` from `@ambiki/impulse-view-components/helpers` ([#435](https://github.com/Ambiki/impulse_view_components/pull/435))
- `Impulse::ToastRegionComponent`, `Impulse::ToastComponent`, `showToast()` and `showToast.promise()` from `@ambiki/impulse-view-components/toast`: short messages in one region per page, which moves into an open modal dialog so its toasts stay usable ([#421](https://github.com/Ambiki/impulse_view_components/pull/421))
- `Impulse::AjaxSelectComponent` takes its default error from the `impulse.autocomplete.error` translation ([#420](https://github.com/Ambiki/impulse_view_components/pull/420))
- `Impulse::SelectComponent` and `AjaxSelectComponent` take their default blankslate from the `impulse.autocomplete.blankslate` translation, and `TimeZoneSelectComponent` from `impulse.time_zone_select.blankslate` ([#419](https://github.com/Ambiki/impulse_view_components/pull/419))
- `Impulse::SheetComponent`, a modal dialog pinned to the right edge of the screen and filling its height, built on `<awc-dialog>` ([#414](https://github.com/Ambiki/impulse_view_components/pull/414))
- `Impulse::DialogComponent`'s `with_header` slot renders its block between the title and the close button, and hides them with `visually_hide_title:` and `hide_close_button:` ([#410](https://github.com/Ambiki/impulse_view_components/pull/410))
- `Impulse::MonthCalendarComponent` and `<awc-month-calendar>`, a grid of a year's months for choosing one, whose heading drills up to years ([#386](https://github.com/Ambiki/impulse_view_components/pull/386))
- `Impulse::YearCalendarComponent` and `<awc-year-calendar>`, a grid of years for choosing one, a decade at a time ([#380](https://github.com/Ambiki/impulse_view_components/pull/380))
- `Impulse::WeekCalendarComponent` and `<awc-week-calendar>`, the date calendar's grid for choosing a week, committed as its first and last days ([#378](https://github.com/Ambiki/impulse_view_components/pull/378))
- `Impulse::DateCalendarComponent` and `<awc-date-calendar>`, a grid of a month's days for choosing one, to show inline or in a popover ([#377](https://github.com/Ambiki/impulse_view_components/pull/377))

### Changed

- A local `<awc-autocomplete>` resets only to the values an option offers ([#459](https://github.com/Ambiki/impulse_view_components/pull/459))
- An ajax `<awc-autocomplete>` activates the first option of a response once the user has typed, as a local one does. It activated the selected option when the response had it ([#446](https://github.com/Ambiki/impulse_view_components/pull/446))
- `<awc-autocomplete>`'s `combobox`, `selectVariant`, `markSelected` and `tags` are private, and its `checkIfListIsEmpty` and `toggleSelectedClass` are removed. They were undocumented ([#444](https://github.com/Ambiki/impulse_view_components/pull/444))
- `<awc-autocomplete>` is built on the package's own combobox, and `@ambiki/combobox` is no longer a dependency. Home and End move the caret in its input, where they moved to the first and last option ([#438](https://github.com/Ambiki/impulse_view_components/pull/438))
- `impulse_view_components` depends on view_component `~> 4.24.0`, up from `~> 4.17.0` ([#430](https://github.com/Ambiki/impulse_view_components/pull/430))
- **Breaking:** `Impulse::PopoverComponent` takes a required `title:`, and `with_header` and `with_body` on itself, as `Impulse::DialogComponent` does. `with_panel` and `header.with_title` are removed ([#416](https://github.com/Ambiki/impulse_view_components/pull/416))
- `<awc-dialog>` scales in with `@starting-style`, scales out where the browser supports `overlay`, and doesn't animate under `prefers-reduced-motion` ([#415](https://github.com/Ambiki/impulse_view_components/pull/415))
- `Impulse::PopoverComponent`'s close button is an icon button, `.awc-popover-close-btn` with a `bi-x` icon, as the dialog's is. It was Bootstrap's `.close` ([#412](https://github.com/Ambiki/impulse_view_components/pull/412))

### Fixed

- Fixed an ajax `<awc-autocomplete>` showing the options for what the user had typed after its listbox closed and opened again, and requesting them once it had closed ([#451](https://github.com/Ambiki/impulse_view_components/pull/451))
- Fixed `<awc-popover>` staying open, and `useFocusOut` not calling back, when a right click moves focus to a field outside ([#448](https://github.com/Ambiki/impulse_view_components/pull/448))
- Fixed a required `<awc-autocomplete>` losing `required` on its input after a DOM morph, so that its form could be submitted empty ([#441](https://github.com/Ambiki/impulse_view_components/pull/441))
- Fixed a multiple `<awc-autocomplete>` going by the selection it had before a DOM morph: it selected options whose tags were gone, and committing one deselected nothing ([#441](https://github.com/Ambiki/impulse_view_components/pull/441))
- Fixed `<awc-autocomplete>` no longer being announced as a combobox, and no longer committing the option the user clicks, after a DOM morph ([#439](https://github.com/Ambiki/impulse_view_components/pull/439))
- Fixed a multiple `<awc-autocomplete>` putting `aria-multiselectable` on its input, where it isn't allowed, and not on its listbox ([#438](https://github.com/Ambiki/impulse_view_components/pull/438))
- Fixed `<awc-dialog>`, and `scrollLock`, leaving the page unable to scroll after two dialogs closed in the order they opened ([#435](https://github.com/Ambiki/impulse_view_components/pull/435))
- Fixed `<awc-dialog>` closing when a press inside it is released on the backdrop. It closes only when the press and the release both land there ([#417](https://github.com/Ambiki/impulse_view_components/pull/417))
- Fixed `useOutsideClick`, and so `<awc-popover>`, counting a press inside a shadow root in a boundary as outside when released outside it ([#417](https://github.com/Ambiki/impulse_view_components/pull/417))

## [0.10.0] - 2026-11-10

### Added

- `--awc-` design tokens on `:where(:root)`, which an app overrides from any selector: scales such as `--awc-gray-6`, aliases such as `--awc-neutral-line`, and component tokens such as `--awc-popover-max-width` ([#382](https://github.com/Ambiki/impulse_view_components/pull/382))

### Changed

- `<awc-popover>`'s corners are 8px (`--awc-radius-4`), up from 4px ([#383](https://github.com/Ambiki/impulse_view_components/pull/383))
- `<awc-popover>` is at most `--awc-popover-max-width` (20rem) wide, up from `$popover-max-width` (276px), with a white header (`--awc-popover-header-bg`). `<awc-dialog>`'s margins come from `--awc-dialog-margin-y` and `--awc-dialog-margin-y-sm-up`, not `$modal-dialog-margin`. Borders are `#d2daea`, from `#d0d7de` ([#382](https://github.com/Ambiki/impulse_view_components/pull/382))
- **Breaking:** `Impulse::PopoverComponent` nests its header and body in a `with_panel` slot, whose arguments reach the panel. `title:` is removed: set the title with the header's `with_title` ([#381](https://github.com/Ambiki/impulse_view_components/pull/381))
- **Breaking:** `select` and `time_zone_select` in a form without a model take the selected option from the view's instance variable named after the form, such as `@user` for `scope: :user`, as Rails' own fields do ([#368](https://github.com/Ambiki/impulse_view_components/pull/368))

### Deprecated

- `--white`, `--n300`, `--color-*`, `--rounded-*`, `--fs-*`, `--fw-*`, `--shadow-*`, `--space-*`, and the autocomplete's custom properties that end in `-color`, `-lh` or `-fw`. They keep working until 1.0; use their `--awc-` replacements, such as `--awc-radius-5` for `--rounded-xl` ([#382](https://github.com/Ambiki/impulse_view_components/pull/382))

### Removed

- **Breaking:** Import paths under `@ambiki/impulse-view-components/dist/`, deprecated in 0.9.0. Getting Started lists the paths that replace them ([#372](https://github.com/Ambiki/impulse_view_components/pull/372))
- **Breaking:** The gem's Sprockets bundle, `impulse_view_components.js` and `impulse_view_components.css`, which the engine added to every app's precompile list. Load the components from the npm package ([#361](https://github.com/Ambiki/impulse_view_components/pull/361))

### Fixed

- Fixed `select`, `ajax_select` and `time_zone_select` raising when the object name ends in `[]`, such as `scope: "item[]"` ([#368](https://github.com/Ambiki/impulse_view_components/pull/368))
- Fixed the search field of `select`, `ajax_select` and `time_zone_select` rendering a `namespace` attribute when `skip_default_ids` is set ([#368](https://github.com/Ambiki/impulse_view_components/pull/368))
- Fixed `select`, `ajax_select` and `time_zone_select` leaving `index`, such as from `fields_for`, out of their field names and ids ([#363](https://github.com/Ambiki/impulse_view_components/pull/363))
- Fixed a stopped `<awc-anchor>` jumping to the viewport's top-left corner when its `anchor-id` changed or it reconnected ([#362](https://github.com/Ambiki/impulse_view_components/pull/362))

## [0.9.1] - 2026-11-06

### Fixed

- Fixed `<awc-popover>` showing open, and throwing when it opens or closes, in browsers without the Popover API (before Chrome 114, Firefox 125 and Safari 17). There the panel stays in the page, stacked with `$zindex-popover` and hidden while the popover is closed ([#365](https://github.com/Ambiki/impulse_view_components/pull/365))

## [0.9.0] - 2026-11-05

### Added

- `Impulse::ClipboardCopyComponent` (`<awc-clipboard-copy>`), a button that copies text to the clipboard ([#348](https://github.com/Ambiki/impulse_view_components/pull/348))
- `--rounded-xl` (12px) in the border radius scale ([#344](https://github.com/Ambiki/impulse_view_components/pull/344))
- Style import paths: `/base`, then `/<element>` or the bare path for Sass, and `/styles.css` precompiled for apps without Sass ([#331](https://github.com/Ambiki/impulse_view_components/pull/331))
- Shorter import paths: `/<element>` (such as `/popover`) and `/hooks`, which export by name and with the types their APIs use. Bundlers drop what an app doesn't import ([#330](https://github.com/Ambiki/impulse_view_components/pull/330))
- `toggle()` on `<awc-popover>` takes the event that toggled it, so that one press asks each popover to hide once ([#324](https://github.com/Ambiki/impulse_view_components/pull/324))
- `useFocusOut`, a hook that calls back when focus moves to an element outside its boundaries, such as on Tab past a popover's last element ([#322](https://github.com/Ambiki/impulse_view_components/pull/322))
- `keep-flipped` on `<awc-anchor>` (`keep_flipped:` on `Impulse::AnchorComponent`) and `keepFlipped` on `useFloatingUI`, which keep the side a floating element flipped to while it's positioned ([#320](https://github.com/Ambiki/impulse_view_components/pull/320))
- `awc-autocomplete:commit` carries `selected` in its detail, so listeners can tell whether the commit selected or deselected the option ([#311](https://github.com/Ambiki/impulse_view_components/pull/311))
- `requestShow()` and `requestHide()` on `<awc-popover>`, `<awc-dialog>` and `<awc-autocomplete>`, which emit a cancelable `show` or `hide` before acting ([#302](https://github.com/Ambiki/impulse_view_components/pull/302))
- `Impulse::SelectComponent`'s block form can group options with `with_group` ([#299](https://github.com/Ambiki/impulse_view_components/pull/299))
- Added `auto-size` and `auto-size-padding` to `<awc-anchor>` (`auto_size:` and `auto_size_padding:` on `Impulse::AnchorComponent`) ([#274](https://github.com/Ambiki/impulse_view_components/pull/274))
- `useFloatingUI` accepts a function for its options, read on every reposition, and exports its options type as `UseFloatingUIOptions` ([#273](https://github.com/Ambiki/impulse_view_components/pull/273))
- Every prefixed autocomplete event is now declared, so `show`, `shown`, `hide`, `hidden`, `clear` and `reset` listeners receive a typed `CustomEvent` alongside `commit` and `remove`. The four ajax events (`loadstart`, `load`, `error`, `loadend`) are unchanged — they stay unprefixed and non-bubbling ([#255](https://github.com/Ambiki/impulse_view_components/pull/255))
- Autocomplete now infers its API types from the selection mode and source: `value`/`removeValue` resolve by narrowing on `multiple`, and `setValue`'s `text` requirement by narrowing on the new `ajax` getter. Exported `SingleAutocompleteElement` / `MultipleAutocompleteElement` / `LocalAutocompleteElement` / `AjaxAutocompleteElement` types allow pinning the shape explicitly ([#217](https://github.com/Ambiki/impulse_view_components/pull/217))
- Added `GlobalEventHandlersEventMap` entries for the dialog and popover events so listeners receive a typed `CustomEvent` ([#216](https://github.com/Ambiki/impulse_view_components/pull/216))

### Changed

- **Breaking:** Requires Rails 7.1 and `view_component` 4.17, which brings [ViewComponent 4's breaking changes](https://github.com/ViewComponent/view_component/releases/tag/v4.0.0). It raises `ViewComponent::ReusedInstanceError` when an app renders one component instance more than once ([#346](https://github.com/Ambiki/impulse_view_components/pull/346))
- `<awc-dialog>`'s corners are 12px (`--rounded-xl`), up from 4px ([#344](https://github.com/Ambiki/impulse_view_components/pull/344))
- **Breaking:** One click outside, or focus moving out, closes `<awc-popover>` and the popovers nested in it together. A request to hide a popover asks its nested popovers first, and one that refuses keeps it open ([#324](https://github.com/Ambiki/impulse_view_components/pull/324))
- **Breaking:** Elements no longer write their defaults to attributes when they connect, so a selector like `awc-popover[placement="bottom"]` stops matching. Read the property, or render the attribute explicitly. To turn off a Boolean that defaults to on, such as `flip`, set it to `"false"`: removing the attribute now turns it back on ([#321](https://github.com/Ambiki/impulse_view_components/pull/321))
- **Breaking:** `<awc-autocomplete>` auto sizes by default (`auto-size="false"` or `auto_size: false` turns it off), and its listbox is never taller than `--awc-autocomplete-listbox-max-height`. Compiling the SCSS now needs Dart Sass ([#318](https://github.com/Ambiki/impulse_view_components/pull/318))
- **Breaking:** `<awc-popover>` renders in the top layer as `<div role="dialog" popover="manual">` instead of a `<dialog>`. It moves focus in when it opens, returns it to the trigger when it closes, and closes when focus moves out. `handleClose` is gone, and a `<form method="dialog">` inside no longer closes it ([#308](https://github.com/Ambiki/impulse_view_components/pull/308))
- `<awc-dialog>`'s `hide()` and `requestHide()` return a promise, like the popover's and the autocomplete's ([#305](https://github.com/Ambiki/impulse_view_components/pull/305))
- **Breaking:** Removing an open `<awc-popover>`, `<awc-dialog>` or `<awc-autocomplete>` keeps `open`, so re-inserting it opens it again ([#303](https://github.com/Ambiki/impulse_view_components/pull/303))
- **Breaking:** Open and close events now follow native elements: user actions, `requestShow()`, `requestHide()` and `toggle()` emit a cancelable `show` or `hide`, `show()` and `hide()` emit only `shown` or `hidden`, and connecting or removing an element emits nothing. Hand-written `<awc-dialog>` markup needs the `cancel->awc-dialog#handleCancel` and `close->awc-dialog#handleClose` actions for Escape ([#302](https://github.com/Ambiki/impulse_view_components/pull/302))
- The JavaScript now compiles to ES2020, so `?.`, `??` and object spread ship untranspiled. No supported browser is dropped, but bundlers that can't parse ES2020, such as webpack 4, need to transpile the package ([#298](https://github.com/Ambiki/impulse_view_components/pull/298))
- **Breaking:** Renamed `useFloatingUI`'s `referenceElement` and `popupElement` options to `anchorElement` and `floatingElement` ([#278](https://github.com/Ambiki/impulse_view_components/pull/278))
- **Breaking:** `<awc-anchor>`'s `start()` and `stop()` now turn `active` on and off ([#277](https://github.com/Ambiki/impulse_view_components/pull/277))
- **Breaking:** `useFloatingUI` and `<awc-anchor>` now share their defaults: `bottom` placement, with flip and shift on. Hook callers that omit `placement` get `bottom` instead of `bottom-start`, and `<awc-anchor>` now shifts unless `shift` is `false` ([#276](https://github.com/Ambiki/impulse_view_components/pull/276))
- **Breaking:** Requires Ruby 3.4 ([#256](https://github.com/Ambiki/impulse_view_components/pull/256), [#210](https://github.com/Ambiki/impulse_view_components/pull/210))

### Deprecated

- Import paths under `@ambiki/impulse-view-components/dist/`. They keep working; see Getting Started for the paths that replace them ([#330](https://github.com/Ambiki/impulse_view_components/pull/330))

### Removed

- **Breaking:** `click_boundaries:` on `Impulse::PopoverComponent` and `click-boundaries` on `<awc-popover>` ([#323](https://github.com/Ambiki/impulse_view_components/pull/323))

### Fixed

- Fixed the dismiss button of a tag added to a disabled multiple `<awc-autocomplete>`, such as by a form reset or `setValue`, removing the tag ([#337](https://github.com/Ambiki/impulse_view_components/pull/337))
- Fixed `useOutsideClick` calling back for a click without a press, such as from Enter or `click()`, after a right-click, a drag or a prevented click ([#326](https://github.com/Ambiki/impulse_view_components/pull/326))
- Fixed a page morph resetting the defaults of `<awc-autocomplete>`, `<awc-dialog>`, `<awc-popover>` and `<awc-anchor>` ([#321](https://github.com/Ambiki/impulse_view_components/pull/321))
- Fixed the `<awc-autocomplete>` listbox jumping between sides of its control while filtering ([#320](https://github.com/Ambiki/impulse_view_components/pull/320))
- Fixed an auto sized `<awc-anchor>`, `useFloatingUI` floating element or `<awc-autocomplete>` listbox staying squashed instead of flipping to the side of its anchor with more room ([#318](https://github.com/Ambiki/impulse_view_components/pull/318))
- Fixed Enter after a paste committing an option from the previous results in an ajax `<awc-autocomplete>` ([#316](https://github.com/Ambiki/impulse_view_components/pull/316))
- Fixed a response that lands after an ajax `<awc-autocomplete>` closes setting its active option, selection, `no-options` or `error` ([#314](https://github.com/Ambiki/impulse_view_components/pull/314))
- Fixed Enter committing an option hidden by the query in `<awc-autocomplete>`, after pasting text that matches no option ([#314](https://github.com/Ambiki/impulse_view_components/pull/314))
- Fixed a single select `<awc-autocomplete>` leaving the old option marked selected when its value changed while open ([#314](https://github.com/Ambiki/impulse_view_components/pull/314))
- Fixed `<awc-popover>` having no accessible name: it's labelled by its title, or by its trigger ([#308](https://github.com/Ambiki/impulse_view_components/pull/308))
- Fixed `useFloatingUI` and `useOutsideClick` wrapping an element's `disconnected` again every time it moved, which kept old positioners alive ([#307](https://github.com/Ambiki/impulse_view_components/pull/307))
- Fixed setting or removing `open` on `<awc-popover>`, `<awc-dialog>` and `<awc-autocomplete>` not opening or closing them ([#303](https://github.com/Ambiki/impulse_view_components/pull/303))
- Fixed an autocomplete that connects with `open` set not opening its listbox ([#303](https://github.com/Ambiki/impulse_view_components/pull/303))
- Fixed `show()` throwing when called before the element initialized ([#303](https://github.com/Ambiki/impulse_view_components/pull/303))
- Fixed `preventDefault()` on a `show` or `hide` event not stopping the open or close ([#302](https://github.com/Ambiki/impulse_view_components/pull/302))
- Fixed a popover that connects with `open` set not opening ([#302](https://github.com/Ambiki/impulse_view_components/pull/302))
- Fixed `Impulse::TimeZoneSelectComponent` with `multiple: true` not preselecting its `selected` values ([#299](https://github.com/Ambiki/impulse_view_components/pull/299))
- Fixed type declarations that apps using `moduleResolution: node16` couldn't resolve, which turned some types into `any` ([#296](https://github.com/Ambiki/impulse_view_components/pull/296))
- Fixed `<awc-anchor>`'s `fallbackPlacements` being typed as `never[]` ([#295](https://github.com/Ambiki/impulse_view_components/pull/295))
- Fixed the autocomplete ignoring changes to `auto-size` and `auto-size-padding` after it connected ([#292](https://github.com/Ambiki/impulse_view_components/pull/292))
- Fixed an open popover breaking after it's moved in the page ([#282](https://github.com/Ambiki/impulse_view_components/pull/282))
- Fixed removing an open popover from the page throwing a `TypeError` ([#281](https://github.com/Ambiki/impulse_view_components/pull/281))
- Fixed the popover ignoring changes to `placement` after it connected ([#273](https://github.com/Ambiki/impulse_view_components/pull/273))
- Fixed `useFloatingUI` ignoring its `middleware` option. Custom middleware now runs before the arrow is aligned ([#269](https://github.com/Ambiki/impulse_view_components/pull/269))
- Fixed `Impulse::AjaxSelectComponent` raising `NameError` for `OpenStruct` when given `selected:` in an app that doesn't load `ostruct` ([#266](https://github.com/Ambiki/impulse_view_components/pull/266))
- Fixed the autocomplete issuing a request against a source it was no longer using: changing `src`, or removing the element, now cancels a request that is in flight and one that is still waiting out the debounce. Previously a response from the old source could overwrite the options of the new one ([#255](https://github.com/Ambiki/impulse_view_components/pull/255))
- Fixed the `exports` subpath map pointing at directories instead of files, which broke `dist/elements/*`, `dist/hooks/*` and `dist/helpers/*` imports for Node and for TypeScript under `moduleResolution: bundler`/`node16`. Every subpath now maps to a real file and declares a `types` condition, and element stylesheets stay reachable through the `sass`/`style` conditions ([#241](https://github.com/Ambiki/impulse_view_components/pull/241))
- Fixed `useOutsideClick` leaking its `click` listener by switching teardown to `AbortController` ([#215](https://github.com/Ambiki/impulse_view_components/pull/215))

## [0.8.0] - 2026-01-09

### Changed

- The popover now uses the Dialog API behind the scenes ([#187](https://github.com/Ambiki/impulse_view_components/pull/187))

### Fixed

- Return early if `selected` is set as an empty string ([#188](https://github.com/Ambiki/impulse_view_components/pull/188))

## [0.7.2] - 2025-07-04

### Changed

- Turn off adjusting autocomplete's height dynamically by default ([#166](https://github.com/Ambiki/impulse_view_components/pull/165))

## [0.7.1] - 2025-07-04

### Fixed

- Fixed SCSS compile issues when using the `min` CSS function ([#165](https://github.com/Ambiki/impulse_view_components/pull/165))

## [0.7.0] - 2025-07-04

### Added

- Dynamically adjust autocomplete's height ([#159](https://github.com/Ambiki/impulse_view_components/pull/159))
- Add `value` and `text` property to the autocomplete `remove` event ([#152](https://github.com/Ambiki/impulse_view_components/pull/152))
- Add `value` and `text` property to the autocomplete `commit` event ([#151](https://github.com/Ambiki/impulse_view_components/pull/151))

### Fixed

- Clear autocomplete cache when `src` changes ([#153](https://github.com/Ambiki/impulse_view_components/pull/153))
- Return early if popup element is not defined in `useFloatingUI` ([#146](https://github.com/Ambiki/impulse_view_components/pull/146))
- Remote autocomplete should not remove the `loading` attribute on `AbortError` ([#139](https://github.com/Ambiki/impulse_view_components/pull/139))

## [0.6.0] - 2025-02-07

### Added

- Cache autocomplete options if they are fetched remotely ([#123](https://github.com/Ambiki/impulse_view_components/pull/123))

### Fixed

- Return early if panel is not present in `PopoverComponent` ([#134](https://github.com/Ambiki/impulse_view_components/pull/134))
- Fixes an issue where popover was breaking Chrome 133 ([#131](https://github.com/Ambiki/impulse_view_components/pull/131))

## [0.5.1] - 2024-05-14

### Fixed

- Specify autocomplete input placeholder color ([#109](https://github.com/Ambiki/impulse_view_components/pull/109))
- Show autocomplete loading state when fetching options remotely ([#108](https://github.com/Ambiki/impulse_view_components/pull/108))

## [0.5.0] - 2024-04-15

### Added

- Add `data-text` attribute to autocomplete group container ([#97](https://github.com/Ambiki/impulse_view_components/pull/97))

### Fixed

- Mark dialog title's margin as important ([#102](https://github.com/Ambiki/impulse_view_components/pull/102))
- Nested dialog resets `body` padding ([#99](https://github.com/Ambiki/impulse_view_components/pull/99))
- Inherit `namespace` value from parent `impulse_form_with` ([#96](https://github.com/Ambiki/impulse_view_components/pull/96))

## [0.4.0] - 2024-03-05

### Changed

- Make dialog ready for usage ([#86](https://github.com/Ambiki/impulse_view_components/pull/86))

## [0.3.1] - 2024-03-01

### Changed

- Avoid rendering Popover's header by default ([#74](https://github.com/Ambiki/impulse_view_components/pull/74))
- Use [`popover`](https://developer.mozilla.org/en-US/docs/Web/API/Popover_API) API in `PopoverComponent` ([#73](https://github.com/Ambiki/impulse_view_components/pull/73))

### Fixed

- Disabled autocomplete option's description color ([#85](https://github.com/Ambiki/impulse_view_components/pull/85))

## [0.3.0] - 2023-12-21

### Added

- Add description to `AutocompleteComponent` ([#55](https://github.com/Ambiki/impulse_view_components/pull/55))
- Add `TimeZoneSelectComponent` ([#53](https://github.com/Ambiki/impulse_view_components/pull/53))
- Support grouping options in `SelectComponent` and `AjaxSelectComponent` ([#52](https://github.com/Ambiki/impulse_view_components/pull/52))

### Changed

- Replace autocomplete's svg icons with bootstrap icons ([#61](https://github.com/Ambiki/impulse_view_components/pull/61))
- Add `box-shadow`, increase group header `font-weight`, and set cursor to `not-allowed` if option is disabled in autocomplete ([#54](https://github.com/Ambiki/impulse_view_components/pull/54))

### Fixed

- Remove `data-focus-trap-id` attribute from the container after releasing the focus trap ([#51](https://github.com/Ambiki/impulse_view_components/pull/51))
- Loosely look for focusable elements when clicking outside ([#47](https://github.com/Ambiki/impulse_view_components/pull/47))
- Focus popover trigger element when event is initiated via user interaction ([#46](https://github.com/Ambiki/impulse_view_components/pull/46))
- Only hide the last opened popover when clicking outside if there are multiple nested popovers ([#45](https://github.com/Ambiki/impulse_view_components/pull/45))

## [0.2.3] - 2023-09-12

### Added

- Support for nested popovers ([#43](https://github.com/Ambiki/impulse_view_components/pull/43))

## [0.2.2] - 2023-09-11

### Fixed

- Remove overflow and padding when dialog is closed via escape key ([#35](https://github.com/Ambiki/impulse_view_components/pull/35))
- Only prevent outside click event if target is not focusable ([#38](https://github.com/Ambiki/impulse_view_components/pull/38))

### Added

- Add `PopoverComponent` ([#36](https://github.com/Ambiki/impulse_view_components/pull/36))
- Add `focus` and `blur` methods to the autocomplete element ([#40](https://github.com/Ambiki/impulse_view_components/pull/40))
- Add `show` and `hide` methods to the autocomplete element ([#41](https://github.com/Ambiki/impulse_view_components/pull/41))

## [0.2.1] - 2023-08-22

### Changed

- `DialogComponent` styles should be similar to Bootstrap's modal component ([#25](https://github.com/Ambiki/impulse_view_components/pull/25))

### Fixed

- Accept `null` as `arrowElement` ([#26](https://github.com/Ambiki/impulse_view_components/pull/26))

## [0.2.0] - 2023-08-17

### Added

- Add `focusTrap` helper ([#17](https://github.com/Ambiki/impulse_view_components/pull/17))
- Add `AnchorComponent` ([#18](https://github.com/Ambiki/impulse_view_components/pull/18))
- Add `DialogComponent` ([#19](https://github.com/Ambiki/impulse_view_components/pull/19))

### Fixed

- Set `initialClickTarget` to `null` when element gets destroyed ([#16](https://github.com/Ambiki/impulse_view_components/pull/16))
- Avoid closing the dialog element when there are nested autocomplete elements which are still open ([#20](https://github.com/Ambiki/impulse_view_components/pull/20))

## [0.1.3] - 2023-08-03

### Added

- Pass HTML attributes to select choices ([#6](https://github.com/Ambiki/impulse_view_components/pull/6))
- Ability to hide the autocomplete clear button using the `clearable` argument ([#13](https://github.com/Ambiki/impulse_view_components/pull/13))

### Fixed

- Remove `nil` values from `value` array for multiple select ([#8](https://github.com/Ambiki/impulse_view_components/pull/8))
- Make autocomplete clear button border color same as input's background color ([#9](https://github.com/Ambiki/impulse_view_components/pull/9))
- Autocomplete values should not be cleared when element is removed from the DOM ([#12](https://github.com/Ambiki/impulse_view_components/pull/12))

## [0.1.2] - 2023-07-31

### Changed

- Drop build target to `2017`
- Bump impulse version

## [0.1.1] - 2023-07-31

### Fixed

- Bump impulse version ([#4](https://github.com/Ambiki/impulse_view_components/pull/4))

## [0.1.0] - 2023-07-31

### Added

- Everything!

[unreleased]: https://github.com/Ambiki/impulse_view_components/compare/v0.11.2...HEAD
[0.11.2]: https://github.com/Ambiki/impulse_view_components/compare/v0.11.1...v0.11.2
[0.11.1]: https://github.com/Ambiki/impulse_view_components/compare/v0.11.0...v0.11.1
[0.11.0]: https://github.com/Ambiki/impulse_view_components/compare/v0.10.0...v0.11.0
[0.10.0]: https://github.com/Ambiki/impulse_view_components/compare/v0.9.1...v0.10.0
[0.9.1]: https://github.com/Ambiki/impulse_view_components/compare/v0.9.0...v0.9.1
[0.9.0]: https://github.com/Ambiki/impulse_view_components/compare/v0.8.0...v0.9.0
[0.8.0]: https://github.com/Ambiki/impulse_view_components/compare/v0.7.2...v0.8.0
[0.7.2]: https://github.com/Ambiki/impulse_view_components/compare/v0.7.1...v0.7.2
[0.7.1]: https://github.com/Ambiki/impulse_view_components/compare/v0.7.0...v0.7.1
[0.7.0]: https://github.com/Ambiki/impulse_view_components/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/Ambiki/impulse_view_components/compare/v0.5.1...v0.6.0
[0.5.1]: https://github.com/Ambiki/impulse_view_components/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/Ambiki/impulse_view_components/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/Ambiki/impulse_view_components/compare/v0.3.1...v0.4.0
[0.3.1]: https://github.com/Ambiki/impulse_view_components/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/Ambiki/impulse_view_components/compare/v0.2.3...v0.3.0
[0.2.3]: https://github.com/Ambiki/impulse_view_components/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/Ambiki/impulse_view_components/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/Ambiki/impulse_view_components/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/Ambiki/impulse_view_components/compare/v0.1.3...v0.2.0
[0.1.3]: https://github.com/Ambiki/impulse_view_components/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/Ambiki/impulse_view_components/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/Ambiki/impulse_view_components/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/Ambiki/impulse_view_components/releases/tag/v0.1.0
