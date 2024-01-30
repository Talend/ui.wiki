## Overview
As we build more and more components with our own stylings, tokens and design system own components and guidelines, we want to get rid of bootstrap dependencies that are hard to maintain, outdated (using v2), and that follows other patterns in term of styling and usability. 

## What is actually used
- `@talend/bootstrap-theme` that is used primarily fo styling (class and sass variables) 
- `@talend/react-bootstrap` that is a library of react components used in combination with bootstrap own components

## TODO List
- [ ] Remove `@talend/react-bootstrap` and `@talend/bootstrap-theme` from all apps
  - [x] TMC
  - [ ] TDP ?
  - [ ] TDS ?
  - [ ] ...
- [ ] Remove `@talend/react-bootstrap` from all packages on UI and UI-EE
  - [x] react-containers
  - [x] react-forms
  - [x] react-faceted-search
  - [ ] react-components
  - [ ] ui-ee sharing
  - [ ] ui-ee datagrid
- [ ] Remove `@talend/bootstrap-theme` from all packages on UI and UI-EE
  - [x] react-containers
  - [x] react-faceted-search
  - [ ] react-forms
  - [ ] react-components
  - [ ] ui-ee

## How to ?