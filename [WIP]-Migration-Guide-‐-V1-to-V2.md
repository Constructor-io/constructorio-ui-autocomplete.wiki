> ⏸️ V2 is still in the works. This library is currently still in v1.

# Migration Guide - V1 to V2
As we continue to develop and improve our Open Source Autocomplete UI Library, there will be instances where we will modify or deprecate existing interfaces/functionality for newer, more intuitive ones. Changes that break existing functionality will only be rolled out in **Major** releases. Changes made within the current version will be made backwards compatible

This guide will serve to document and flag future, potentially breaking changes, and assist you as we migrate from v1 to v2.

## Deprecation List
Items that are to be deprecated are marked within the source code with the tag `@deprecated`.

### CSS Classes
The following components/functions will have discontinued CSS Classes in v2.

#### useCioAutocomplete's `getItemProps` and `SectionItem`
useCioAutocomplete's `getItemProps` and `SectionItem` will no longer return the classname:
- `cio-item-[SECTION_TYPE]` where `SECTION_TYPE` is either “Products” or “Search Suggestions”.

Instead,
- They will be nested under a parent element with one of the following classnames: `.cio-section-products`, `.cio-section-search-suggestions`, `.cio-section-custom`.
- They will continue to return the classname `cio-item`.



#### useCioAutocomplete's `getSectionProps` and `SectionItemList`
useCioAutocomplete's `getSectionProps` and `SectionItemList` will no longer return the following classnames:
- `.[SECTION_TYPE]` - where `SECTION_TYPE` is either “Products” or “Search Suggestions”
  - This class has now been refactored to `.cio-section-[SECTION_TYPE]`

- `.[POD_ID]` - Where `POD_ID` refers to a recommendation pod id
  - For Recommendations Sections, data attributes `data-cnstrc-recommendations=true` and `data-cnstrc-recommendations-pod-id=[POD_ID]` will be surfaced in its place.

- `.[DISPLAY_NAME]` - For sections with a display name defined
  - For custom sections, data attributes `data-cnstrc-custom-section=true` and `data-cnstrc-custom-section-name=[DISPLAY_NAME]` will be surfaced in its place.

- `.cio-sectionName`.
    - This class has now been refactored to `.cio-section-name`.
