## URL Fragment Identifiers
Manifest loads a few sample maps by default. To see other maps, you can load a local json file in the manifest format, or you can pass it a reference to a different kind of resource.


`#manifest` - `https://manifest.supplystudies.com/#manifest-` [`URL`] - Loads a Manifest JSON file, it expects a relative or full URL after the dash.
* https://manifest.supplystudies.com/#manifest-json/samples/amazon.json
* https://manifest.supplystudies.com/#manifest-https://manifest.supplystudies.com/json/samples/amazon.json


`#gsheet` - `https://manifest.supplystudies.com/#gsheet-` [`REFERENCE_ID`] - Loads a Manifest from a structured Google Sheet, it expects the reference id to the publicly shared google sheet after the dash.
* https://manifest.supplystudies.com/#gsheet-1w7gGETKfHD68JcZkDg7q_6b5Z8b0YqtkRGJRYMndY1Q

`#collection` - `https://manifest.supplystudies.com/#collection-` [`URL`] - Loads a collection of Manifests, as a [structured json file](https://github.com/hock/Manifest/blob/master/src/lib/json/cases/mediaindustries_spring2021.json), it expects a relative or full URL after the dash.
* https://manifest.supplystudies.com/#collection-json/cases/medialogistics_spring2023.json

`#smap` - `https://manifest.supplystudies.com/#smap-` [`INDEX`] - Loads a legacy sourcemap, it expects an index number drawn from the [archived sourcemap repository](https://github.com/hock/smapdata).
* https://manifest.supplystudies.com/#smap-5333