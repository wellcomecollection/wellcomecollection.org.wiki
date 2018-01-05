## Quirk
At the moment, if you update the alt text or attribution (copyright), you will need to un-embed the image, and re-embed it for the changes to take affect.

<img width="515" alt="image showing how to un-emebd content from prismic" src="https://user-images.githubusercontent.com/31692/34609357-4adae636-f214-11e7-8a62-6862f395886a.png">


## Alt text
When you preview an article out of Prismic, you’ll now be able to see if `alt` text is missing – any images without `alt` text will have an orange/green striped background.

![an image with alt text displaying what an image without alt text looks like in Prismic preview](https://user-images.githubusercontent.com/1394592/30656209-31976664-9e2b-11e7-808f-2750e3ede581.png)

You can also add [this Chrome extension](https://chrome.google.com/webstore/detail/wot-no-alt-text/kgbpjllbohhfbbpofhhofideflfcmpfh) that behaves the same way (you can click on the extension’s icon to toggle the stripes on and off for the the current tab). This has the added benefit of working on pages that aren't visible via preview in Prismic.

[This Webaim article](http://webaim.org/techniques/alttext/#context) has guidelines for good `alt` text.


## Attribution (copyright)
In order to add [Title, Author, Subject, License (TASL)](https://wiki.creativecommons.org/wiki/Best_practices_for_attribution#Title.2C_Author.2C_Source.2C_License) information to images, you can add the following pieces of pipe-delimited information in the ‘Copyright’ section of the details for an image in Prismic:

`title` | `author` | `sourceName` | `sourceLink` | `license` | `copyrightHolder` | `copyrightLink`

If one or more of these pieces of information isn’t available, a pipe should still be added – i.e. there should always be six `|` characters.

e.g.

`Lifebuoy Soap`||`Wellcome Collection`|`https://wellcomecollection.org/works/jmekuydh`|`CC-BY-NC`||

![Image showing an image with TASL information added](https://user-images.githubusercontent.com/1394592/30656266-6cfcb484-9e2b-11e7-8804-3155bd2b6837.png)

If they’re used, `sourceLink` and `copyrightLink` should be fully qualified urls (i.e. including `https://`).

If used, the `license` should be written as one of the following:

| Text to enter | Linked text displayed           |
| ------------- |---------------|
| `PDM`         | [Public Domain](https://creativecommons.org/publicdomain/mark/1.0/) |
| `CC0`         | [CC0](https://creativecommons.org/publicdomain/zero/1.0/)      |
| `CC-BY`       | [CC BY](https://creativecommons.org/licenses/by/4.0/)      |
| `CC-BY-NC`    | [CC BY-NC](https://creativecommons.org/licenses/by-nc/4.0/)      |
| `CC-BY-NC-ND` | [CC BY-NC-ND](https://creativecommons.org/licenses/by-nc-nd/4.0/)      |

[There is also a handy little tool to take a bit of the pain out of writing the info](https://s3-eu-west-1.amazonaws.com/tzitzit.wellcomecollection.org/index.html).