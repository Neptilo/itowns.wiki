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
    
    style Entry fill:#e1f5e1,stroke:#333,stroke-width:2px,color:#000
    style Processing fill:#e1f0ff,stroke:#333,stroke-width:2px,color:#000
    style Async fill:#fff4e1,stroke:#333,stroke-width:2px,color:#000
    style Rendering fill:#ffe1f0,stroke:#333,stroke-width:2px,color:#000
```

## Update cycle
```mermaid
---
config:
  layout: dagre
---
flowchart LR
    Start([Start])
    
    subgraph MainLoop["MainLoop"]
        Update["<b>#update</b><br/>────────────<br/>• Filter update sources<br/>&nbsp;&nbsp;relevant to<br/>&nbsp;&nbsp;GeometryLayer<br/>• attachedLayer.preUpdate<br/>• geometryLayer.preUpdate<br/>&nbsp;&nbsp;→ returns nodes<br/>• updateElements with<br/>&nbsp;&nbsp;nodes<br/>• &nbsp;geometryLayer.postUpdate"]
    end
    
    subgraph TiledGeometryLayer["TiledGeometryLayer"]
        PreUpdate["<b>preUpdate</b><br/>────────────<br/>• Collect ColorLayers &<br/>&nbsp;&nbsp;ElevationLayers<br/>• Find common ancestor<br/>&nbsp;&nbsp;or level0Nodes<br/>• Prepare<br/>&nbsp;&nbsp;colorLayersOrder<br/>• Cleanup render target<br/>&nbsp;&nbsp;cache<br/>• Return array of nodes<br/>&nbsp;&nbsp;to process"]
        
        Update2["<b>update</b><br/>(for each node)<br/>────────────<br/>• Check visibility<br/>&nbsp;&nbsp;(culling)<br/>• Test subdivision<br/>&nbsp;&nbsp;criteria:<br/>&nbsp;&nbsp;- all raster tiles<br/>&nbsp;&nbsp;&nbsp;&nbsp;loaded<br/>&nbsp;&nbsp;- no pending subdivision<br/>&nbsp;&nbsp;- elevation delta zoom<br/>&nbsp;&nbsp;- screen space error"]
        
        CheckSubdivide{Should<br/>subdivide?}
        
        SubdivideNode["<b>subdivideNode</b><br/>────────────<br/>• Set pendingSubdivision<br/>• Set material.visible<br/>&nbsp;&nbsp;= pendingSubdivision<br/>• Set layersNeedUpdate<br/>• Defer children<br/>&nbsp;&nbsp;creation (microtask)<br/>&nbsp;&nbsp;to break the recursive<br/>&nbsp;&nbsp;updateElements chain<br/>• Return node.children<br/>&nbsp;&nbsp;to update"]
        
        ConvertChildren["<b>convert</b><br/>(for each sub-extent)<br/>────────────<br/>• Create TileGeometry<br/>• Create LayeredMaterial<br/>• Create TileMesh<br/>• attachedLayer.onNodeCreated<br/>• Add to parent<br/>• notifyChange"]
        
        ShowNode["<b>Display node</b><br/>────────────<br/>• material.visible =<br/>&nbsp;&nbsp;node.visible<br/>• Set layersNeedUpdate<br/>• Clear children if any"]
        
        CheckAttached{getObjectToUpdate<br/>ForAttachedLayers<br/>returns element?}
        
        UpdateAttachedLoop["For each ready<br/>attachedLayer:<br/>Call RasterLayer.update<br/>on<br/>attachedLayer with<br/>element"]
        
    end

    DataFetchingPipeline["Data<br/>fetching<br/>pipeline"]
    
    End([End])
    
    Start --> Update
    Update --> PreUpdate
    PreUpdate --> Update2
    Update2 --> CheckSubdivide
    
    CheckSubdivide -->|Yes| SubdivideNode
    CheckSubdivide -->|No| ShowNode
    
    SubdivideNode --> CheckAttached
    SubdivideNode -.->|"microtask"| ConvertChildren
    ConvertChildren -.->|"notifyChange"| Update
    ShowNode --> CheckAttached
    
    CheckAttached -->|Yes| UpdateAttachedLoop
    CheckAttached -->|No| Update2
    
    UpdateAttachedLoop --> DataFetchingPipeline
    DataFetchingPipeline -->|"Next node"| Update2
    
    Update2 -->|"All nodes processed"| End
    
    style Start fill:#e1f5e1,color:#000
    style End fill:#e1f5e1,color:#000
    style PreUpdate fill:#e1f0ff,color:#000
    style Update2 fill:#e1f0ff,color:#000
    style Update fill:#e1f0ff,color:#000
    style SubdivideNode fill:#e1f0ff,color:#000
    style ConvertChildren fill:#ffe1f0,color:#000
    style ShowNode fill:#ffe1f0,color:#000
    style UpdateAttachedLoop fill:#e1f0ff,color:#000
```

## Data fetching pipeline
```mermaid
---
config:
  layout: elk
---
flowchart LR
    Start([Start])
    
    subgraph RasterLayer["RasterLayer"]
        direction TB
        Update["<b>update</b>"]
        CheckRasterTile{RasterTile in<br/>node material?}
        AddRaster["<b>addRasterTile</b><br/>────────────<br/>• Create RasterColorTile<br/>&nbsp;&nbsp;or RasterElevationTile<br/>&nbsp;&nbsp;(layer, tiles)<br/>• initFromParent<br/>&nbsp;&nbsp;(getRasterTileParent)<br/>• material.addRasterTile<br/>• No more update if<br/>&nbsp;&nbsp;layer has no data<br/>• Set color tiles order"]
        GetRaster[Get existing RasterTile<br/>from material]
        CheckLoad{Layer visible and<br/>not frozen, node and<br/>material visible,<br/>RasterTile not finished?}
        MarkDirty["<b>material.layersNeedUpdate</b><br/>= true"]
    end
    
    subgraph RasterTile["RasterTile"]
        direction TB
        Load["<b>load</b>"]
        CheckCanUpdate{Can try update?<br/>Check state}
        BuildCommand["• Determine next<br/>level to fetch<br/>• Build command with<br/>&nbsp;&nbsp;source/destination<br/>&nbsp;&nbsp;extents and priority"]
        SetTextures2["<b>setTextures</b><br/>────────────<br/>• Set textures<br/>• Update state:<br/>&nbsp;&nbsp;success or no more<br/>&nbsp;&nbsp;update possible"]
        HandleError["<b>handlingError</b><br/>Retry later or<br/>definitive<br/>error"]
        CheckElevation{ElevationTile?}
        UpdateMinMax["<b>updateMinMaxElevation</b><br/>Scan texture data"]
    end
    
    subgraph Scheduler["Scheduler"]
        Execute["<b>execute</b><br/>──────────<br/>Get provider by<br/>layer.protocol,<br/>enqueue in<br/>command queue"]
    end
    
    subgraph Provider["DataSourceProvider"]
        ExecuteCommand["<b>executeCommand</b><br/>────────────<br/>• layer.getData for<br/>&nbsp;&nbsp;each source extent<br/>&nbsp;&nbsp;(cached by key)<br/>• source.loadData +<br/>&nbsp;&nbsp;layer.convert<br/>• allSettled: fails only<br/>&nbsp;&nbsp;if all extents fail<br/>• Return Promise<Texture[]>"]
    end
    
    subgraph TileMesh["TileMesh"]
        SetBBoxZ["<b>setBBoxZ</b>"]
    end
    
    End([Data loaded,<br/>ready for rendering])
    
    Start --> Update
    Update --> CheckRasterTile
    CheckRasterTile -->|No| AddRaster
    CheckRasterTile -->|Yes| GetRaster
    AddRaster --> CheckLoad
    GetRaster --> CheckLoad
    CheckLoad -->|No| End
    CheckLoad -->|Yes| Load
    
    Load --> CheckCanUpdate
    CheckCanUpdate -->|No| End
    CheckCanUpdate -->|Yes| BuildCommand
    BuildCommand --> Execute
    
    Execute --> ExecuteCommand
    ExecuteCommand -->|Textures| SetTextures2
    ExecuteCommand -->|Error| HandleError
    HandleError --> MarkDirty
    
    SetTextures2 --> CheckElevation
    CheckElevation -->|Yes| UpdateMinMax
    CheckElevation -->|No| MarkDirty
    UpdateMinMax --> SetBBoxZ
    SetBBoxZ --> MarkDirty
    MarkDirty --> End
    
    style Start fill:#e1f5e1,color:#000
    style End fill:#e1f5e1,color:#000
    style Update fill:#e1f0ff,color:#000
    style AddRaster fill:#e1f0ff,color:#000
    style Load fill:#e1f0ff,color:#000
    style BuildCommand fill:#e1f0ff,color:#000
    style HandleError fill:#e1f0ff,color:#000
    style Execute fill:#fff4e1,color:#000
    style ExecuteCommand fill:#fff4e1,color:#000
    style SetTextures2 fill:#e1f0ff,color:#000
    style UpdateMinMax fill:#ffe1f0,color:#000
    style SetBBoxZ fill:#ffe1f0,color:#000
    style MarkDirty fill:#ffe1f0,color:#000
```

## Class Structure

The following class diagram shows the key classes and their relationships in the tile loading system:

```mermaid
---
config:
  layout: dagre
---
classDiagram
    namespace MaterialStructure {
    class LayeredMaterial {
        +RasterColorTile[] colorTiles
        +RasterElevationTile[] elevationTiles
        +RenderTargetCache renderTargetCache
        +boolean layersNeedUpdate
        +addRasterTile(rasterTile)
        +removeTile(id)
        +getTile(id) RasterTile
        +getAllTiles() RasterTile[]
        +getTiles(ids) RasterTile[]
        +setColorTileIds(ids)
        +markAsRendered()
        +getCurrentElevationTile() RasterElevationTile
        +updateLayersUniforms(renderer)
    }
    }

    namespace RasterStructure {
    class RasterTile {
        <<abstract>>
        +Layer layer
        +Tile[] tiles
        +THREE.Texture[] textures
        +number level
        +LayerUpdateState state
        +load(requester, view) Promise
        +hasData() boolean
        +getZoomDelta() number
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
        +getObjectToUpdateForAttachedLayers(obj)
    }

    class TiledGeometryLayer {
        +TileMesh[] level0Nodes
        +RenderTargetCache renderTargetCache
        +preUpdate(context, sources) TileMesh[]
        +update(context, layer, node)
        +subdivision(context, node) boolean
        +subdivideNode(context, node)
        +convert(requester, extent) TileMesh
    }

    class RasterLayer {
        +Class rasterTile
        +hasData(node) boolean
        +update(context, layer, node)
        +addRasterTile(node) RasterTile
        +removeRasterTile(node)
        +getRasterTileParent(node)* RasterTile
        +onNodeCreated(node)
    }

    class ColorLayer {
        +addRasterTile(node) RasterColorTile
        +getRasterTileParent(node) RasterColorTile
    }

    class ElevationLayer {
        +addRasterTile(node) RasterElevationTile
        +getRasterTileParent(node) RasterElevationTile
        +onNodeCreated(node)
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
        +Record~string,LayerUpdateState~ layerUpdateState
        +Map~string,Tile[]~ _tms
        +setBBoxZ(elevation?)
        +onBeforeRender(renderer)
        +getExtentsByProjection(tms) Tile[]
        +findCommonAncestor(tile) TileMesh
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
    RasterElevationTile --o "0..*" LayeredMaterial : contains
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
