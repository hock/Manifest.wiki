# Overview Tab
`Name` - The `Name` column is the name for your Manifest document, this is usually the name of an object (iPhone 14 Manifest, for example.)

`Description`  - The `Description` column provides a space for an overall description of your Manifest document, which will appear at the top of the Manifest. You can include markdown formatting like _italics_, and links like https://supplystudies.com etc.) in the description.

`Additional Notes` - The `Additional Notes` column provides a space to keep any additional notes that don't really belong in the main description. This is kept as part of your Manifest document, but not displayed in a prominent way in any Manifest visualizations. You can use markdown formatting like `_italics_` and urls like https://supplystudies.com will be automatically linked.

# List Tab
The rows in list tab represent the nodes that make up the Manifest document. Generally speaking, these are usually things like a part, supplier, or site (for example, parts like batteries, screens, and cases, companies like Apple, Foxconn, or Samsung, named facilities like factories, distribution hubs, or retail stores, etc.). However, they could represent any meaningful, discrete entity associated with the Manifest, even more abstract things like specific people, events, and ideas. Some Manifest documents might collapse many entities into a single row (for example, an entire row labeled "Retail Stores"). Others might list a few example nodes from a larger set ("Sample North American Factory, Sample Asian Factory, etc.). Generally speaking, we believe that being as specific as possible is usually to the benefit of the Manifest document, even if it produces a lot of repetitious content-listing ALL of the distribution hubs in a supply chain, for example.) For more information about how to organize a Manifest document, see best practices HERE. 

`Index` - Every row in the list tab needs to have an `Index`. Except in exceptional circumstances, this should just be a list that begins at 1 and increases with each subsequent row you add (so 1,2,3,4,5... etc.). Skipping or repeating numbers should be avoided. The `Index` defines the order rows appear in for the Manifest document as well as identifier for the `DestinationIndex` column.

`Name` - The `Name` to associate with the given node, usually a part, supplier, or site. For example: Lithium Battery, Foxconn, Shenzhen Assembly Facility.

`Description` - The main content for the node, this is the textual `Description` of what this node is written in as much detail as is reasonable. It can include with markdown-style formatting like `_italics_`.

Category - The Category column represents categories, keywords, or tags associated with each given node. Generally speaking, categories allow you to define qualitative variables associated with a given node--traits or conditions that apply to them, but which cannot be otherwise quantified. For example, you might tag any node associated with "upstream" companies providing components or materials to a Manifest for a product as #supplier. All categories must be prefixed with a hash (#). A node can have multiple categories, and each category should be separated with a comma (,) and no additional spaces, for example: `#supplier,#factory,#upstream`. While one could add whatever categories one might like, since one of the primary uses for categories in Manifest is to filter and show all nodes matching a given category, it usually makes sense to ensure that categories are standardized across nodes and applicable to more than one node.

Images 
Location 
Geocode 
DestinationIndex 
Measure 
Sources 
AdditionalNotes
 | Categories you define prefixed with hash (#), multiple categories should be seperated by commas (like: #factory,#warehouse,#retail) | Full URLS (http://etc.etc....jpg) to any good images, multiple image URLS should be seperated by commas. | As detailed an address as possible (but general is ok too--like "China") | A Latitude/longitude pair, seperated by a comma | Does this connect to any other nodes (in this direction). Their index should be listed, seperated by commas (like: 1,2,3,5,11) | If you have some numeric value for all (or most) of the nodes, we should track it. It can be entered in the format: name of measurement,value,unit, for example: weight,10,KG. Multiple measures can be sperated by semicolons. | Full URLS (http://etc.etc....jpg) to any good sources for information about this node, multiple source URLS should be seperated by commas. | Any additional details that you want ot keep track of.

0 | Sample | Sample description, ). | #sample,#categories,#testing | http://test.com/image.jpg,http://test.com/image2.jpg | 26 Testing Rd. Testville, NY | 40.712776,-74.005974 | 1,2,3,5,11 | weight,10,KG;water use,12,L | http://test.com/source1.htm,http://test.com/source2.htm | Some sample notes (you can also use markdown formatting like _italics_).

