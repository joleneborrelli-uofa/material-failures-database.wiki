The International Image Interoperability Framework (IIIF) represents standards that allow for the organization and presentation of digitized collections. The collections may be of physical objects. The IIIF was first conceived as a way for museums and libraries to archive artwork and books to display them digitally. 

The IIIF operates around the concept of a manifest. The manifest contains metadata about a collection, such as its title, author, date of publication, annotations etc. It also contains [JSON](https://www.json.org/json-en.html) objects which describe each item in a collection including its file location, display parameters, id, format and more. The manifest object is used by a viewing application to display the images in a collection as well as to manage which tiled sections of the image to show on zoom in, out and while panning. 

In the materials failure database, the url of the manifest is passed to the Mirador viewer which interprets it and displays the manifest's collection. To explore how Mirador is implemented in this application, open `Viewer.component.js`. Manifests are generated using a script which is described in the [Image Processing wiki page](https://github.com/joleneborrelli-uofa/material-failures-database/wiki/Image-Processing).

Follow the links below for more information about the IIIF and manifests:
* [What is IIIF?](https://iiif.io/community/faq/#what-are-the-benefits-of-iiif)
* [How To Use IIIF Resources and Image Viewers](https://iiif.io/explainers/using_iiif_resources/)
* [Simple Manifest Recipe](https://iiif.io/api/cookbook/mvm-image/)

