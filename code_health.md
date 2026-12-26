# Code Health

## 2026-12-26 - Look for Trouble

<!-- generated-by: llm-quality-scan -->

- repo: `lancer1977/RetroPie-Manager`
- path: `lancer1977/RetroPie-Manager`
- branch: `dev`
- trigger: scheduled
- reviewed_at_utc: 2026-12-26T08:45:41Z
- reviewed_from: `3c3ce552919dacf0eac67c0d3116669bd81d7341`
- validation_commands:
  - `ruff check --select E9,F63,F7,F811,F821,F823,B,ASYNC,S110,S112,S324,S602,S605`
  - `eslint --no-config-lookup --format json`
  - `shellcheck -f json1 -S warning`
- next_review_at: 2027-01-09T00:00:00Z

### code issues

- active:
  - LQS-a98bd2bd | high | Shadowing of global property 'undefined'. | `project/webapp_statics/js/foundation5/foundation.js:9` (`undefined`) | (function ($, window, document, undefined) {
  - LQS-a73ef0b9 | high | Variable 'el' is already declared in the outer scope | `project/webapp_statics/js/foundation5/foundation.js:1032` (`el`) | var el = this.S(el)
  - LQS-3d0860c7 | high | Variable 'i' is already defined. | `project/webapp_statics/js/foundation5/foundation.js:1070` (`i`) | for (var i = 0; i < count; i++) {
  - LQS-bcfcc33b | high | 'current' is already defined. | `project/webapp_statics/js/foundation5/foundation.js:1332` (`current`) | var current = current // S(this), target = target // current, next = current.next('li'), settings = current.closest('[' + self.attr_name() + ']').data(self.attr_name(true) + '-init'), image = S(e.target);
  - LQS-1a4b59e3 | high | 'target' is already defined. | `project/webapp_statics/js/foundation5/foundation.js:1333` (`target`) | var current = current // S(this), target = target // current, next = current.next('li'), settings = current.closest('[' + self.attr_name() + ']').data(self.attr_name(true) + '-init'), image = S(e.target);
  - LQS-c912a1cd | high | The value assigned to 'settings' is not used in subsequent statements. | `project/webapp_statics/js/foundation5/foundation.js:1342` (`settings`) | var current = current // S(this), target = target // current, next = current.next('li'), settings = current.closest('[' + self.attr_name() + ']').data(self.attr_name(true) + '-init'), image = S(e.target);
  - LQS-df81784f | high | Unused assignment | `project/webapp_statics/js/foundation5/foundation.js:1441` (`grid_outerHTML`) | grid_outerHTML = '';
  - LQS-8233fd68 | high | Unused assignment | `project/webapp_statics/js/foundation5/foundation.js:1475` (`loaded`) | loaded = {};
  - LQS-d3eda164 | high | Avoid using Object.prototype method 'hasOwnProperty' on target object | `project/webapp_statics/js/foundation5/foundation.js:2407` (`Foundation.utils.hasOwnProperty`) | if (Foundation.utils.hasOwnProperty(media_query)) {
- false_positives: none
- stale:
  - LQS-827eadd4 | 2026-12-25T08:30:01Z | not observed at 3c3ce552 | verify and close if resolved
  - LQS-85de05d1 | 2026-12-25T08:30:01Z | not observed at 3c3ce552 | verify and close if resolved
  - LQS-efc980eb | 2026-12-25T08:30:01Z | not observed at 3c3ce552 | verify and close if resolved
- reopened:
  - LQS-d8cc3cb3 | high | Avoid using Object.prototype methods directly on objects | `project/webapp_statics/js/foundation5/foundation.js:914` (`hasOwnProperty`) | this.settings.patterns.hasOwnProperty(pattern)
  - LQS-d85ec2d3 | high | 'settings' is already defined. | `project/webapp_statics/js/foundation5/foundation.js:1931` (`settings`) | var settings;
- status: active

### next

- recommended_next_slice: Fix `LQS-d8cc3cb3` (Avoid using Object.prototype methods directly on objects) in `project/webapp_statics/js/foundation5/foundation.js:914`
- owner: repository-owner
- follow_up_owner: repository-owner
- next_revisit_date: 2027-01-09
- next_work_picker_offered: housekeeping
- next_work_picker_choice: pending
