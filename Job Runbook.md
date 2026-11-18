# Community Engagement Early Warning Deck Runbook
Below is an explanation of how to operate the job to create the Early Warning Deck.

The job is available at the following link: https://cms-dataconnect.cloud.databricks.com/jobs/224376011799569?o=667862292061707

## Steps to Running the Job
To invoke the job, the user simply navigates to the job at the above link or through any other means. Once there, the user should click the small arrow next to 'Run now' in the top right of the screen. This should present several options including 'Run now with different setting'. Select that.


![image_1794954447607.png](./Supporting Images/image_1794954447607.png "image_1794954447607.png")

Once the user selects 'Run now with different settings' they will be presented with a pop-over panel. That panel will include a box, around the center right, that includes 'Parameters' Click the pencil next to the '202603' (or similar) value and change it to the month you would like the report for, in that format (YYYYMM).

![image_1794954456621.png](./Supporting Images/image_1794954456621.png "image_1794954456621.png")

Then, at the bottom right, click 'Run'. 

Once the job completes, the user can pick up the output in the associated volume. As of right now: /Volumes/dc_prod_working_catalog/community_engagement/community_engagement_volume/

Click on the correct file (usually the newest), and select the download arrow in the middle top of the popup.

![image_1795019104019.png](./Supporting Images/image_1795019104019.png "image_1795019104019.png")
