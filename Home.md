# Tile Loading Pipeline Documentation

This documentation has been refactored into modular diagrams for better clarity and maintainability.

## Detailed Diagrams

1. **[Update Cycle](flowchart-tile-loading-update-cycle.mmd)**

2. **[Data Fetching Pipeline](flowchart-tile-loading-data-fetch.mmd)**

3. **[Material Rendering]**
   - LayeredMaterial.updateLayersUniforms
   - Visible layer filtering and sorting
   - DataArrayTexture creation and population
   - GPU uniform updates
   - RenderTarget caching strategy
   - Usage tracking for deferred disposal