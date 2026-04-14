## Task 2 – Export of Filtered Product List

### Description

Filtering is already implemented. Extend the frontend with export functionality for the currently filtered product list.

The exported file must reflect exactly what the user currently sees after applying filters. Since the data is tabular, the primary export format should be CSV. JSON export may be added as an extra.

### Acceptance Criteria

- User can export the currently filtered product list
- Exported content matches the active filters
- CSV export is implemented
- Export works for text and numeric fields
- Exported file has usable column headers
- Export works from the existing list/filter screen without breaking current filtering behavior

### Definition of Done

- Export action is available from the list page
- CSV file download works correctly
- Exported dataset matches the filtered UI state
- Existing filtering remains unchanged and functional
- Implementation is clean and easy to use
