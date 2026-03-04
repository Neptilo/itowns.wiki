# Tile Loading Pipeline Documentation

This documentation describes the tile loading pipeline in iTowns, from frame update detection through data fetching.

## Overview

The tile loading pipeline follows this high-level flow:

1. **MainLoop.step** checks if a frame update is needed
2. If update is needed due to **update sources** (camera movement, layer changes):
   - **[Update cycle](#update-cycle)** processes the geometry layer hierarchy
   - **[Data fetching pipeline](#data-fetching-pipeline)** loads textures for those nodes
3. The loaded **texture arrays** are then used during rendering
4. **Render Scene** draws the updated geometry

```mermaid
---
title: Diagram Legend
description: Color conventions used in iTowns tile loading flowcharts
---

flowchart LR
    subgraph Legend["Class group"]
        direction LR
        
        Entry["<b>Entry/Exit Points</b><br/>─────────────<br/>Start and end of flows"]
        Processing["<b>Main Processing Logic</b><br/>─────────────<br/>Core update operations"]
        Async["<b>Async Operations</b><br/>─────────────<br/>Scheduler, Provider,<br/>network operations"]
        Elevation["<b>Elevation Processing</b><br/>─────────────<br/>Min/max calculation,<br/>bbox updates"]
        Render["<b>Rendering Related</b><br/>─────────────<br/>Material updates,<br/>GPU operations"]
    end
    
    Entry ~~~ Processing
    Processing ~~~ Async
    Async ~~~ Elevation
    Elevation ~~~ Render
    
    style Entry fill:#e1f5e1,stroke:#333,stroke-width:2px
    style Processing fill:#e1f0ff,stroke:#333,stroke-width:2px
    style Async fill:#fff4e1,stroke:#333,stroke-width:2px
    style Elevation fill:#e1ffe1,stroke:#333,stroke-width:2px
    style Render fill:#ffe1f0,stroke:#333,stroke-width:2px
```

## Update cycle
```mermaid
flowchart LR
    Start([Start])
    
    subgraph MainLoop["MainLoop"]
        Update["<b>#update</b><br/>────────────<br/>• Filter update sources relevant to GeometryLayer<br/>• attachedLayer.preUpdate<br/>• geometryLayer.preUpdate → returns nodes<br/>• updateElements with nodes<br/>•&nbsp;geometryLayer.postUpdate"]
    end
    
    subgraph TiledGeometryLayer["TiledGeometryLayer"]
        PreUpdate["<b>preUpdate</b><br/>────────────<br/>• Collect ColorLayers & ElevationLayers<br/>• Find common ancestor or level0Nodes<br/>• Prepare colorLayersOrder<br/>• Cleanup render target cache<br/>• Return array of nodes to process"]
        
        Update2["<b>update</b><br/>(for each node)<br/>────────────<br/>• Check visibility (culling)<br/>• Test subdivision criteria"]
        
        CheckSubdivide{Should<br/>subdivide?}
        
        SubdivideNode["<b>subdivideNode</b><br/>────────────<br/>• convert: create new TileGeometry<br/>• Create new LayeredMaterial<br/>• Create new TileMesh children<br/>• Add to parent"]
        
        CheckAttached{getObjectToUpdateForAttachedLayers<br/>returns element?}
        
        UpdateAttachedLoop["For each attachedLayer:<br/>Call RasterLayer.update on attachedLayer with element"]
        
        SetLayersNeedUpdate[Set material.layersNeedUpdate = true]
    end

    DataFetchingPipeline["Data<br/>fetching<br/>pipeline"]
    
    End([End])
    
    Start --> Update
    Update --> PreUpdate
    PreUpdate --> Update2
    Update2 --> CheckSubdivide
    
    CheckSubdivide -->|Yes| SubdivideNode
    CheckSubdivide -->|No| CheckAttached
    
    SubdivideNode --> CheckAttached
    
    CheckAttached -->|Yes| UpdateAttachedLoop
    CheckAttached -->|No| SetLayersNeedUpdate
    
    UpdateAttachedLoop --> DataFetchingPipeline
    DataFetchingPipeline --> SetLayersNeedUpdate
    
    SetLayersNeedUpdate -->|"Next node"| Update2
    Update2 -->|"All nodes processed"| End
    
    style Start fill:#e1f5e1
    style End fill:#ffe1e1
    style PreUpdate fill:#fff4e1
    style Update2 fill:#e1f0ff
    style SubdivideNode fill:#f0e1ff
    style DataFetchingPipeline fill:#ffe1f0
    
    style Start fill:#e1f5e1
    style End fill:#ffe1e1
    style SubdivideNode fill:#f0e1ff
```

## Data fetching pipeline
```mermaid
flowchart LR
    Start([Start])
    
    subgraph RasterLayer["RasterLayer"]
        direction TB
        Update["<b>update</b>"]
        CheckVisible{Layer visible<br/>and data<br/>available?}
        CheckRasterTile{RasterTile<br/>exists?}
        SetupRaster["<b>setupRasterNode</b><br/>Create RasterColorTile or<br/>RasterElevationTile<br/>initFromParent"]
        GetRaster[Get existing RasterTile<br/>from material]
    end
    
    subgraph RasterTile["RasterTile"]
        direction TB
        Load["<b>load</b>"]
        CheckCanUpdate{Can try update?<br/>Check state}
        BuildCommand["• Determine next<br/>level to fetch<br/>• Build command with<br/>extents and priority"]
        SetTextures2["<b>setTextures</b>"]
        CheckElevation{ElevationTile?}
        UpdateMinMax["<b>updateMinMaxElevation</b><br/>Scan texture data"]
    end
    
    subgraph Scheduler["Scheduler"]
        Execute["<b>execute</b><br/>──────────<br/>Enque in<br/>command queue"]
    end
    
    subgraph Provider["Provider"]
        ExecuteCommand["<b>executeCommand</b><br/>────────────<br/>• Route by protocol type<br/>• WMTS/WMS/TMS → Fetcher.texture<br/>• Other → Fetcher.json/arrayBuffer<br/>• Convert data to textures<br/>• Return Promise<Texture[]>"]
    end
    
    subgraph TileMesh["TileMesh"]
        SetBBoxZ["<b>setBBoxZ</b>"]
    end
    
    End([Data loaded,<br/>ready for rendering])
    
    Start --> Update
    Update --> CheckVisible
    CheckVisible -->|No| End
    CheckVisible -->|Yes| CheckRasterTile
    CheckRasterTile -->|No| SetupRaster
    CheckRasterTile -->|Yes| GetRaster
    SetupRaster --> Load
    GetRaster --> Load
    
    Load --> CheckCanUpdate
    CheckCanUpdate -->|No| End
    CheckCanUpdate -->|Yes| BuildCommand
    BuildCommand --> Execute
    
    Execute --> ExecuteCommand
    ExecuteCommand --> SetTextures2
    
    SetTextures2 --> CheckElevation
    CheckElevation -->|Yes| UpdateMinMax
    CheckElevation -->|No| End
    UpdateMinMax --> SetBBoxZ
    SetBBoxZ --> End
    
    style Start fill:#e1f5e1
    style End fill:#ffe1e1
    style Load fill:#e1f0ff
    style Execute fill:#fff4e1
    style ExecuteCommand fill:#ffe1f0
    style SetTextures2 fill:#e1ffe1
    
    style Start fill:#e1f5e1
    style End fill:#ffe1e1
```


---

Last updated: 2026-03-04