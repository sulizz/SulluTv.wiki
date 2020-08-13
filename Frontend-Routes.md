# **Frontend Routes**
Our components are organized as follows:

* Root
   * App
      * Header
      * (Main Component goes here)

The following routes, defined in App, will render components after Header 
* `/`
  * `videoIndex`
       * `videoIndexItems`

* `/signin`
  * `SessionForm`

* `/signup`
   * `SessionForm`

* `/channel/upload`
  * `uploadForm`

* `/channel/:video_id/edit`
  * `uploadForm`

* `/videos/:video_id`  
   * `VideoShow`
   * `videoIndexItems`
   * `LikesCompoment`
   * `CommentIndex`
     * `CommentIndexItems`
   

   

