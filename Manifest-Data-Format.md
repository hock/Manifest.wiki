Manifest is not only a visualization platform, it is a document format for describing supply chains, trade networks, and other logistical structures. Manifest documents are JSON files that correspond to the Manifest Schema:  
* https://github.com/hock/Manifest/tree/master/src/lib/json/schema 

Measures - Manifest treats some measures specially. A measure for starttime, for examples, indicates when a node becomes relevant to the supply chain, and a measure for endtime indicates when it ceases to be relevant (a node can have a starttime without having an endtime).