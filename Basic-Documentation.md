## URL Fragment Identifiers
Manifest loads a few sample maps by default. To see other maps, you can load a local json file in the manifest format, or you can pass it a reference to a different kind of resource.


`#manifest` - `https://manifest.supplystudies.com/#manifest-` [`URL`] - Loads a Manifest JSON file, it expects a relative or full URL after the dash.
* https://manifest.supplystudies.com/#manifest-json/samples/amazon.json
* https://manifest.supplystudies.com/#manifest-https://manifest.supplystudies.com/json/samples/amazon.json


`#manifest` - `https://manifest.supplystudies.com/#manifest-` [`URL`] - Loads a Manifest JSON file, it expects a relative or full URL after the dash.
* https://manifest.supplystudies.com/#manifest-json/samples/amazon.json
* https://manifest.supplystudies.com/#manifest-https://manifest.supplystudies.com/json/samples/amazon.json


`#smap` - `https://manifest.supplystudies.com/#smap-` [`INDEX`] - Loads a legacy sourcemap, it expects an index number drawn from the [archived sourcemap repository](https://github.com/hock/smapdata).
* https://manifest.supplystudies.com/#smap-5333