1. [Log in](https://console.cloud.google.com/) to the Google Cloud Platform, and [select an existing project](https://console.cloud.google.com/iam-admin/projects) or press the "Create Project" button.
2. From the project's [API Manager](https://console.cloud.google.com/apis/library), select the [Credentials](https://console.cloud.google.com/apis/credentials) tab in the sidebar.
3. Create a [API Key](https://console.cloud.google.com/apis/credentials/key?type=CLIENT_SIDE).
4. Copy the generated key. It will be format `AIzaSyXXXXXXXXXXXXXXXXXXXXXXXXXXX`
5. Open `https://www.googleapis.com/youtube/v3/channels?id=UCBR8-60-B28hp2BmDPdntcQ&part=statistics&key=AIzaSyXXXXXXXXXXXXXXXXXXXXXXXXXXX` (do not forget to replace in the link with your generated key)
6. (Optional*) An error message will appear. Find a link like this `https://console.developers.google.com/apis/library/youtube.googleapis.com?project=YOUR_PROJECT_ID` and `Click Enable API`
7. Final step. Test: Repeat step 5. If there are no Errors, then you have succeeded. Copy the key to the extension.

#### Alternative guides
- [Youtube video](https://www.youtube.com/results?search_query=How+to+create+a+YouTube+API+key&sp=CAASBAgFEAE%253D)
- [Post (has image)](https://www.slickremix.com/docs/get-api-key-for-youtube/)
