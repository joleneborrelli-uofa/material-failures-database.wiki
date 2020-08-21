The images are processed using a script written by Peter Binkely at the DSC in the Cameron Library. His communications are the following:

> Jolene, having gathered my thoughts and experimented a bit, I think the best solution for getting your images served as static IIIF from Github is to manage them as part of a Wax Jekyll site. (I think we talked a bit about this approach last time we spoke). Here are step-by-step instructions for a bare-bones site, which will consist of just the IIIF derivatives needed to allow manifest-based access to the images. It's a lot of steps to set up but once that's done it's not complicated to generate and regenerate the site, and it saves you from having to think about the IIIF level at all.

The step-by-step instructions that follow are to generate the images so that they are zoomable i.e. they can be used in a viewing application that supports zooming in on the image. This is accomplished by making tiled sections of the images at different resolutions. They are 'stitched' together as the user pans over the image and zooms in or out. The viewer that is being used in the application at the time of writing this issue is the [Mirador](https://github.com/ProjectMirador/mirador) viewer. The wiki on their GitHub page contains valuable information about set up. Previous viewers that have been experimented with were [Universal Viewer](https://universalviewer.io/), however due to bugginess Mirador was ultimately selected.

### Step-By-Step Instructions
1. Install Ruby and Bundler, needed for the Jekyll-based Wax project: https://jekyllrb.com/docs/installation/

2. Create a github repo which will provide the public service of the IIIF derivatives. I've tested with https://github.com/pbinkley/test-wax-without-wax/ , so the repo is called test-wax-without-wax and services from https://pbinkley.github.io/test-wax-without-wax/ . Clone it to your workstation.

3. Download the zip of the minicomp/wax project from https://codeload.github.com/minicomp/wax/zip/master

4. Unzip it - it will create a directory called 'wax-master'

5. Within that directory run 'bundle install' to install the Ruby dependencies

6. Delete the sample content: _data/*.csv , _data/raw_images/qatar , and img/derivatives

7. We will create a new collection newcoll (or whatever you like): edit _config.yml, at line 67 change qatar to newcoll; at line 71 change qatar.csv to newcoll.csv; and at line 73 change 'raw_images/qatar' to 'raw_images/newcoll'.

8. Also in _config.yml, update the url and baseurl fields (this is what will be used for paths in the manifests): at lines 23-24, change url value to 'https://<youruser>.github.io'and baseurl value to '/test-wax-without-wax'  (no final slash on either value)

9. Put new images in _data/raw_images/newcoll - no subdirectories - each image must have a unique name, which will be its id

10. Create a csv file _data/newcoll.csv, containing image metadata. It will work with just a single column, headed 'pid', and containing the image file name without extension.
That's the setup; here's the process of generating the IIIF derivatives and hosting them on Github:

11. In the main directory run 'bundle exec rake wax:derivatives:iiif newcoll': this will create the IIIF derivatives (image tiles and json files, including manifests), in img/derivatives/newcoll . It will also modify newcoll.csv, adding extra fields to track the derivatives.

12. Generate the final content by running 'bundle exec jekyll build' (this step inserts the path values in the json derivatives, and writes the whole site in the _site directory)

13. Copy the directory '_site/img' into the root of the service repo (test-wax-without-wax) - commit and push it

14. Modify the settings for the service repo on Github to enable a Github Page using the master branch as the publishing source: https://help.github.com/en/github/working-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site 

15. Once Github processes the change, you can access the manifest at https://pbinkley.github.io/test-wax-without-wax/img/derivatives/iiif/testimg1/manifest.json , and view it in Universal Viewer: http://universalviewer.io/uv.html?manifest=https://pbinkley.github.io/test-wax-without-wax/img/derivatives/iiif/testimg1/manifest.json

16. When you want to add more images, just put them in _data/raw_images/newcoll and add rows for them to _data/newcoll.csv, and rerun the steps above from 'bundle exec rake ...' on. If you need to change an image, it's best to delete the delete the whole img/derivatives directory and let wax regenerate everything.

> If you want to you could go as far as configuring the whole wax site and not just the IIIF derivatives. Then each image would have its own page, you could navigate using metadata, etc. (e.g. https://ericayhayes.github.io/audubon/ ) The Wax documentation is here: https://minicomp.github.io/wiki/wax/ . It probably wouldn't be hard to incorporate your js into the site, if you wanted to implement it that way. Wax uses Jekyll, and you would just have to learn how to configure content in Jekyll. You could also incorporate more metadata and get it mapped into the manifest. 

