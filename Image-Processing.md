# Introduction
The material failures database is designed to be visually oriented and therefore aims to present images of failure in the highest definition possible. To accomplish this, images are processed to support zooming so that the user can zoom in and out of an image without losing image quality. To generate zoomable images, tiled sections of an image are created at different resolutions. When loaded into a viewing application that supports zoomable images, the tiled sections are 'stitched' together as the user pans over the image and zooms in or out. 

The viewer used in the application is the [Mirador](https://github.com/ProjectMirador/mirador) viewer. The Mirador GitHub page contains a wiki with valuable information about set up, troubleshooting and stylizing. Other viewers have been experimented with, such as the [Universal Viewer](https://universalviewer.io/). However, Mirador was ultimately selected due to its lack of bugginess and superior features.

The images are displayable in the Mirador viewer through the creation of manifests which follow the standards of the International Image Interoperability Framework (IIIF). To read more about the IIIF and how it's standards are used in this application, please visit the [IIIF Standards and Use wiki page](https://github.com/joleneborrelli-uofa/material-failures-database/wiki/IIIF-Standards-and-Use).

# Processing
Images are processed using a script written by [Peter Binkley](https://github.com/pbinkley) at the [Digital Scholarship Centre](https://library.ualberta.ca/locations/dsc) in the Cameron Library at the University of Alberta. Note that for images to be processed, they must be 4096px in width or height and smaller.

1. Install Ruby and Bundler, needed for the Jekyll-based Wax project: https://jekyllrb.com/docs/installation/.

2. Download the zip of the minicomp/wax project from https://codeload.github.com/minicomp/wax/zip/master.

3. Unzip it - it will create a directory called `wax-master`.

4. Navigate to https://github.com/pbinkley/postwax and follow the instructions under "Installation and use".

5. Within the `wax-master` directory, run `bundle install` to install the Ruby dependencies.

6. Delete the sample content: `_data/*.csv`, `_data/raw_images/qatar`, and `img/derivatives`

7. Create a new collection. In this example, the collection will be called `newcoll`. 
* Edit the `_config.yml` file:
   * At line 67, change `qatar` to the name of the new collection, `newcoll`. 
   * At lines 23-24, update the url and baseurl fields to the location where the images will be served from, with no final slash. 
* At line 71 change, `qatar.csv` to `newcoll.csv`. 
* At line 73 change, `raw_images/qatar` to `raw_images/newcoll.csv`.

8. Put images to be processed in `_data/raw_images/newcoll`. The images must each have a unique name that will serve as its id. If the images are put in subdirectories, the subdirectories must each have a unique name that will serve as its id. For images to remain in order, the naming scheme must be alphabetical or numerical ascending. Numerical names must be used with caution as 10.jpg will come before 1.jpg. 

9. Create a csv file `_data/newcoll.csv`. This file will contain image metadata. The most basic csv file will contain a single column called `pid` which will have the names of the images to be processed without their file extensions or the names of the subdirectories. Other column names include `label` which will name the image collections.

10. Open a command line interface and navigate to the `wax-master` main directory. Run `bundle exec rake wax:derivatives:iiif newcoll`. This will create the IIIF derivatives (image tiles and json files, including manifests), in `img/derivatives/newcoll`. It will also modify `newcoll.csv`, adding extra fields to track the derivatives.

11. Generate the final content by running `bundle exec jekyll build` (this step inserts the path values in the json derivatives, and writes the whole site in the _site directory).

12. Run `bundle exec rake postwax:level0_workarounds`.

13. Copy the directory '_site/img' into the directory that the images will be served from.

14. When more images are to be added, put them in `_data/raw_images/newcoll` and add rows for them to `_data/newcoll.csv`. Rerun steps 10 to 11. If an image needs to be changed, it's best to delete the entire `img/derivatives` directory and let wax regenerate all new files.

### Correspondence
The chain of correspondence which led to the development of this script can be found [here](https://github.com/joleneborrelli-uofa/material-failures-database/issues/78).



