To release the first version of a new EPS model (i.e. the first release of a particular EPS region), you need to follow the same steps as outlined in the checklist [Tasks to release a new version of an existing model](Tasks-to-release-a-new-version-of-an-existing-model), with the following additions:

1. Inform the web developer of the upcoming release in advance.  This gives the web developer time to build a new production server for the region and any other required preparatory tasks.

2. Immediately before or after creating the release in GitHub, log into the EI Administrator GitHub account and change the region's repository privacy setting to "Public".  _Important Exception: Skip this step for regions where we agreed not to make the input data and model available for download, such as the China region with NCSC data and the Zhejiang region._

3. Web Developer: Add the region to the region selector used on each region's landing page.

4. Web Developer: Add the region to the global landing page.  This typically requires adding a pin to the map, as well as adding the region to the list of links on the left side, and if the region is not contained within another region, updating the bar graph at the right.

5. Web Developer: Add Pingdom monitoring to the new server.