The ‘Gif-video’ component in Prismic has three parts:

1. A caption – this is text that will display below the video (as per editorial images)
2. A video – currently this has to be an `mp4` file
3. A poster frame – this is an image file.

The poster frame will be displayed before the video begins to play, as well as on browsers that don't support HTML video (not many nowadays). Any TASL information to appear with the video should be added to the copyright field for the poster frame ([in the same way as it’s added for other editorial images](https://github.com/wellcometrust/wellcomecollection.org/wiki/CMS:-Images#attribution-copyright)).

Ideally the poster frame should be the first frame of the video.

This online tool can be used to convert a pre-existing .gif file into an .mp4 video: https://ezgif.com/gif-to-mp4.

When creating or converting videos, you should limit the width to 480px (the largest width they can appear at in the sidebar) –  unfortunately we’re not currently able to dynamically resize video widths in the same way we can with images, so this has to be a manual step for now. This online tool is good for resizing video: http://www.videosmaller.com/.

We’ll definitely look at ways to streamline/automate as much of this as possible in the future.