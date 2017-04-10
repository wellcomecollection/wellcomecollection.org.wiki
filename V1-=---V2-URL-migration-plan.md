After chatting to @alfraser86 the plan is as follows:

1. If we can find URL parity with V1, then we will use use our [Nginx proxy](https://github.com/wellcometrust/wellcomecollection.org/tree/master/nginx-proxy) to proxy content to prev.wellcomecollection.org.
  e.g: `/explore`
1. If there is no parity for new content created specifically for V2, we will use the `next.wellcomecollection.org` domain to allow users to view this content.
  e.g: `/articles/a-drop-in-the-ocean-daniel-regan`

The reason for this, specifically `2.` is that if we need to remove the proxy as V2 is broken, down, a bad experience for our users, etc, we can turn the proxy off and the content from V1 will be there as a safety net.

We do not feel adding new functionality to V1 is resource well spent (in the case of `2.` - writing a service to talk to the Wordpress API from Drupal).

There will be some work in making sure we redirect `next.` traffic appropriately, but that is resource we are willing to spend.
