Manifest is not only a visualization platform, it is a document format for describing supply chains, trade networks, and other logistical structures. Manifest documents are JSON files that correspond to the Manifest Schema:  
* https://github.com/hock/Manifest/tree/master/src/lib/json/schema 

![](https://github.com/hock/Inventory/blob/7ceafe311bd354fb40fa5c9b89d163a4e2e68c3a/ManifestWiki/Manifest-Data.png)

Measures - Manifest treats some measures specially. A measure for starttime, for examples, indicates when a node becomes relevant to the supply chain, and a measure for endtime indicates when it ceases to be relevant (a node can have a starttime without having an endtime).