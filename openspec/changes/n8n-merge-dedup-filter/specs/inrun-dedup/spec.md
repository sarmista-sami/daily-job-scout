## ADDED Requirements

### Requirement: In-run deduplication removes same job from multiple sources
A Code node SHALL deduplicate the merged array by `url_clean` using a Set, keeping only the first occurrence of each URL.

#### Scenario: Same job appears from two sources
- **WHEN** the merged array contains two items with identical `url_clean`
- **THEN** only the first item (by array order) SHALL remain in the output

#### Scenario: All jobs are unique
- **WHEN** all items in the merged array have distinct `url_clean` values
- **THEN** all items SHALL be passed through unchanged
