To release the first version of a new EPS model (i.e. the first release of a particular EPS region), you need to follow the same steps as outlined in the checklist [Tasks to release a new version of an existing model](Tasks-to-release-a-new-version-of-an-existing-model), with the following additions:

## Tasks for EPS Team Member

1. Inform the web developer of the upcoming release in advance.  This gives the web developer time to build a new production server for the region and any other required preparatory tasks.

2. Immediately before or after creating the release in GitHub, log into the EI Administrator GitHub account and change the region's repository privacy setting to "Public".  _Important Exception: Skip this step for regions where we agreed not to make the input data and model available for download, such as the China region with NCSC data and the Zhejiang region._

3. Ensure that the `web_assets` folder in the latest commit contains:
    * the landing page background (2000 pixels width by 780 pixels height, with focal point right-of-center and a fade on the left side)
    * the social media sharing image (1200 pixels width by 630 pixels height, with focal point centered, no fade).  This is typically based on the same source image as the landing page image but cropped differently and without a fade applied.
    * logo images for EI and for any partner organization (ideally .svg format, otherwise transparent-background .png)

4. Ensure that the "Software License and Image Credits" doc page (at `docs/software-license.md`) contains an "Image Credits" section containing source info for the image used as the landing page and social media image.  Refer to the `docs/software-license.md` file in the U.S. documentation as an example.

## Tasks for Web Developer

1. Add the region to the region selector used on each region's landing page.

2. Add the region to the global landing page.  This typically requires adding a pin to the map, as well as adding the region to the list of links on the left side, and if the region is not contained within another region, updating the bar graph at the right.

3. Add Pingdom monitoring to the new server.