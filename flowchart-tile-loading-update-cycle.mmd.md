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