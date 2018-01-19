The ‘Gif-video’ component in Prismic has four parts:

1. A caption – this is text that will display below the video (as per editorial images)
2. A video – currently this has to be an `mp4` file
3. A TASL field – [to be filled in in the same format as for editorial images](https://github.com/wellcometrust/wellcomecollection.org/wiki/CMS:-Images#attribution-copyright).
4. A playback rate select field – this is a multiplication factor of the video speed, i.e `1` = original speed, `0.5` is half speed and `2` is 2x original speed.

This online tool can be used to convert a pre-existing `gif` file into an `mp4` video: https://ezgif.com/gif-to-mp4.

When creating or converting videos, you should limit the width to 480px (the largest width they can appear at in the sidebar) –  unfortunately we’re currently unable to dynamically resize video widths in the same way we can with images, so this has to be a manual step for now. This online tool is good for resizing video: http://www.videosmaller.com/.

We’ll definitely look at ways to streamline/automate this further.