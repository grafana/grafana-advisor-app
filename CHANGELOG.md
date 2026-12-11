# Changelog

## [1.1.6](https://github.com/grafana/grafana-advisor-app/compare/v1.1.5...v1.1.6) (2026-12-11)


### Bug Fixes

* **test:** transform .mjs files in jest ([#558](https://github.com/grafana/grafana-advisor-app/issues/558)) ([aa5368a](https://github.com/grafana/grafana-advisor-app/commit/aa5368a3e6cb4a0c65d8b8c62542493ccb4f3642))

## [1.1.5](https://github.com/grafana/grafana-advisor-app/compare/v1.1.4...v1.1.5) (2026-11-25)


### Bug Fixes

* **ci:** pin renovate-approve to the evaluated commit and mint the token after claude ([#544](https://github.com/grafana/grafana-advisor-app/issues/544)) ([02e45ad](https://github.com/grafana/grafana-advisor-app/commit/02e45ad7b49896792ee04742fea42bdd5fac27c1))

## [1.1.4](https://github.com/grafana/grafana-advisor-app/compare/v1.1.3...v1.1.4) (2026-11-17)


### Miscellaneous Chores

* release 1.1.4 ([#536](https://github.com/grafana/grafana-advisor-app/issues/536)) ([1c9d3b8](https://github.com/grafana/grafana-advisor-app/commit/1c9d3b8aec7488c0d741fc7791ca92c6a7880de5))

## [1.1.3](https://github.com/grafana/grafana-advisor-app/compare/v1.1.2...v1.1.3) (2026-11-10)


### Bug Fixes

* clarify available plugin updates in Advisor ([#522](https://github.com/grafana/grafana-advisor-app/issues/522)) ([f330427](https://github.com/grafana/grafana-advisor-app/commit/f3304278625cfc0fecc5958f2fb9f72e7ffacab7))

## [1.1.2](https://github.com/grafana/grafana-advisor-app/compare/v1.1.1...v1.1.2) (2026-11-05)


### Bug Fixes

* **loading:** remove top level Suspense from App ([#514](https://github.com/grafana/grafana-advisor-app/issues/514)) ([632d738](https://github.com/grafana/grafana-advisor-app/commit/632d73850b7066f47b062c12a64099a41790dfd2))

## 1.1.1

### Dependencies

- Update dependencies

## 1.1.0

### Features

- Add localization for en-US, es-ES, de-DE (#280)

### Chores

- Update Advisor UI with new Grafana UI changes (#416)
- Remove grafanaAdvisor feature toggle usage (#456)

### Dependencies

- Update dependencies

## 1.0.2

### Bug Fixes

- Defer check-type registration to createChecks (#350)
- Remove levitate Grafana API compatibility check (#291)
- Remove duplicated Advisor breadcrumb (#286)

### Dependencies

- Update dependencies

## 1.0.1

### Bug Fixes

- Fix assistant button in light theme (#284)

## 1.0.0

### Features

- Expose createChecks function (#278)
- Expose first batch of functions (#265)

### Dependencies

- Update dependencies

## 0.0.16

- Use consistent button style
- AppConfig: Avoid rendering empty checks
- Update dependencies

## 0.0.15

### Features

- Add Ask Assistant button alongside LLM button for issues
- Use `/register` endpoint if defined
- Update dependencies

## 0.0.14

### Features

- Zero state redesign
- Update dependencies

## 0.0.13

### Bug Fixes

- Fixes for retry button
- Update dependencies
- Move to tags for versioning

## 0.0.11

### Features

- Increase the limit when listing checks
- Move all global actions to the top
- Add report interaction calls
- Display partial results

### Documentation

- Update README to include configuration instructions
- Update readme for release lifecycle
- Rewording subheader
- Update dependencies
- Add dependabot configuration for GitHub Actions and npm packages
- Update endpoints.gen.ts

## 0.0.10

### Features

- Add LLM suggestions
- Update dependencies

## 0.0.9

### Features

- Show status for each check

## 0.0.8

### Bug Fixes

- Add margin and update text

## 0.0.7

### Bug Fixes

- More small fixes

## 0.0.6

### Features

- Allow to silence issues
- Allow to skip check steps
- Allow to retry a single check
- Add more e2e tests

### Bug Fixes

- Fix publish action permissions
- Use check type name annotation
- Some minor fixes
- Fix workflows

### UX Improvements

- UX improvements
- Add link to feedback and update prerequisites
- Update dependencies
- CD: Enable provisioned plugins Argo Workflow
- Update workflows
- Update CODEOWNERS

## 0.0.5

### Features

- Display the home page under the "Admin" section
- Enable the grafanaAdvisor feature toggle
- Visualize errors
- Enable rendering HTML for ReportError.action
- Use automatically generated client
- Add feedback form
- Enable e2e test
- Home page: refactor and tests
- Add margin to link buttons
- Use creationTimestamp
- Cover components with tests
- Auto enable app
- Add page when missing the feature flag
- Show a success message if no issues are found
- Use collapsables for visualising
- Add icons to the issue titles
- Only show sections that have issues
- Only highlight headers which have issues
- Only show issue count if >0
- Update the highlighting in the CheckSummary
- Display check steps
- Add delete checks button

### Bug Fixes

- Fix isCompleted check
- Fix reloading behavior while running checks
- Fix issue count summary
- Fix ts error caused by a conflict
- Fix update smoke test and README
- Remove AppConfig and fix tests
- Remove unnecessary data getter
- Skip checks that don't have an updated timestamp
- Skip checks if type would be undefined
- Style the links in ReportError.action

### UI Updates

- Update logo and change title
- Coloring the titles by severity
- Add spacing between issues
- Stop highlighting the title (only the icon)
- Revamp action buttons
- Update dependencies
- Add Grafana workflows
- Update LICENSE
- Update README
