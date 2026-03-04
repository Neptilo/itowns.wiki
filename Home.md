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
---
flowchart
    subgraph Legend["Class group"]
        direction LR
        Entry(["Entry/Exit Points"])
        Processing["<b>Main Processing</b><br/>─────────────<br/>Core logic and operations"]
        Async["<b>Async Operations</b><br/>─────────────<br/>Scheduler, network fetching"]
        Rendering["<b>Rendering Related</b><br/>─────────────<br/>Materials, textures,<br/>rendering preparation"]
    end
    
    Entry ~~~ Processing
    Processing ~~~ Async
    Async ~~~ Rendering
    
    style Entry fill:#e1f5e1,stroke:#333,stroke-width:2px
    style Processing fill:#e1f0ff,stroke:#333,stroke-width:2px
    style Async fill:#fff4e1,stroke:#333,stroke-width:2px
    style Rendering fill:#ffe1f0,stroke:#333,stroke-width:2px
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
    style End fill:#e1f5e1
    style PreUpdate fill:#e1f0ff
    style Update2 fill:#e1f0ff
    style SubdivideNode fill:#ffe1f0
    style SetLayersNeedUpdate fill:#ffe1f0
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
    style End fill:#e1f5e1
    style Load fill:#e1f0ff
    style Execute fill:#fff4e1
    style ExecuteCommand fill:#fff4e1
    style SetTextures2 fill:#ffe1f0
```

## Class Structure

The following class diagram shows the key classes and their relationships in the tile loading system:

```mermaid
classDiagram
    namespace MaterialStructure {
    class LayeredMaterial {
        +RasterColorTile[] colorTiles
        +RasterElevationTile elevationTile
        +RenderTargetCache renderTargetCache
        +addColorTile(rasterTile)
        +setElevationTile(rasterTile)
        +updateLayersUniforms(renderer)
    }

    class RasterTile {
        <<abstract>>
        +Layer layer
        +THREE.Texture[] textures
        +LayerUpdateState state
        +load(requester, view) Promise
        +setTextures(textures)
        +initFromParent(parent)
    }

    class RasterColorTile {
    }

    class RasterElevationTile {
        +updateMinMaxElevation()
    }
    }

    namespace LayerHierarchy {
    class Layer {
        <<abstract>>
        +update(context, layer, node)*
    }

    class GeometryLayer {
        +THREE.Object3D object3d
        +Layer[] attachedLayers
    }

    class TiledGeometryLayer {
        +TileMesh[] level0Nodes
        +RenderTargetCache renderTargetCache
        +preUpdate(context, sources) TileMesh[]
        +update(context, layer, node)
        +convert(requester, extent) TileMesh
    }

    class RasterLayer {
        +setupRasterNode(node) RasterTile*
        +update(context, layer, node)
    }

    class ColorLayer {
        +setupRasterNode(node) RasterColorTile
    }

    class ElevationLayer {
        +setupRasterNode(node) RasterElevationTile
    }

    class GlobeLayer {
    }

    class PlanarLayer {
    }

    class FeatureGeometryLayer {
        +convert(data, extent)
    }

    class LabelLayer {
    }
    }

    namespace TileStructure {
    class Tile {
        +string crs
        +number zoom
        +number row
        +number col
    }

    class TileMesh {
        +TileGeometry geometry
        +LayeredMaterial material
        +Extent extent
        +OBB obb
        +Map~string,LayerUpdateState~ layerUpdateState
        +Map~string,Tile[]~ _tms
        +setBBoxZ(elevation)
        +onBeforeRender(renderer)
        +getExtentsByProjection(tms) Tile[]
    }

    class TileGeometry {
        +OBB OBB
    }

    class OBB {
    }
    }

    %% Relationships
    %%% Layer hierarchy
    Layer <|-- GeometryLayer
    GeometryLayer o-- "0..*" Layer : attachedLayers
    Layer <|-- RasterLayer
    GeometryLayer <|-- TiledGeometryLayer
    FeatureGeometryLayer --|> GeometryLayer
    LabelLayer --|> GeometryLayer
    GlobeLayer --|> TiledGeometryLayer
    PlanarLayer --|> TiledGeometryLayer
    RasterLayer <|-- ColorLayer
    RasterLayer <|-- ElevationLayer

    %%% Material structure
    RasterColorTile --|> RasterTile
    RasterElevationTile --|> RasterTile
    RasterColorTile --o "0..*" LayeredMaterial : contains
    RasterElevationTile --o "0..1" LayeredMaterial : contains
    RasterTile o-- "0..*" Tile : has

    %%% Layer tile creations
    ColorLayer ..> RasterColorTile : creates
    ElevationLayer ..> RasterElevationTile : creates
    TiledGeometryLayer ..> TileMesh : creates

    %%% Tile structure
    TileMesh *-- TileGeometry : has
    TileMesh *-- LayeredMaterial : has
    TileMesh *-- OBB : has
    TileMesh o-- "0..*" Tile : has
    TileGeometry *-- OBB : has

    %%% Utils usages
    TileMesh *-- LayerUpdateState : has many
    RasterTile *-- LayerUpdateState : has
```

---

Last updated: 2026-03-04