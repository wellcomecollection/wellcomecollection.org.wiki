## Overview
Content management is being handled through [Prismic](https://prismic.io).

This is a run book for steps specific to content management for [Wellcome Collection](https://next.wellcomecollection.org)
but you can find more thorough, generic guides in the [Prismic documentation](https://intercom.help/prismicio).


## Login
Login to [Prismic](https://wellcomecollection.prismic.io).
If you don't have a login, please email the Digital Experience team.


## Find and edit your content
On the content list, you can either find a piece of content to edit, or create a new piece.

If you are __editing content__, select ["Editorial content"](https://wellcomecollection.prismic.io/documents/working~k=articles&l=en-gb/) from the Collection filter.

You can further filter your results by selecting the editor of the content in the "Author" filter, or by using the free text search in the top right.

You can drag this link to your bookmark bar to save it for later:

<p align="center"><b><a href="https://wellcomecollection.prismic.io/documents/working~k=articles&l=en-gb/">Editorial content list</a></b></p>


## Creating new content
If you're creating a new piece of content, click the "New" button, then select "Editorial".

You can drag this link to your bookmark bar to create content:


<p align="center"><b><a href="https://wellcomecollection.prismic.io/documents~b=working&c=unclassified&l=en-gb/new-articles*new/">New editorial content</a></b></p>


## Editorial content structure
Each piece of Editorial content consists of three parts:
* __Info__: Metadata about the content
* __Promo__: The promo for the content listed on list pages
* __Content__: The body of the content


## Content blocks
The content is broken up into blocks. Each block may contain:
* __Title__: A title to the content block
* __Caption__: A caption for the content block
* __Weight__: The relationship of the block to the content
* __Data__: The meat of the block, which can be of multiple types

## Content block data
Currently we have the following content block types:
* Text
* Editorial images
* Editorial image galleries
* Standfirst
* Quotes
* Excerpts
* Lists
* Embeds
* YouTube embeds
* Instagram embeds
* Twitter embeds

Please note that these are subject to change as the model is a living thing to which we
respond and react to on the needs of our users.

If you notice anything out of date, please let us know.

# Preview
You can go to a preview of your content from within Prismic, just use the all seeing eye in the top right hand side while editing content.

Once you're in a preview, you can use the bookmarklet below to send the link to others:
<p align="center"><b><a href="javascript:(function(){var a = document.cookie.match('\\bio\.prismic\.preview=([^;]*)\\b');var b=a&&a[1];b ? prompt('Go, and preview forth', 'https://next.wellcomecollection.org/preview?token='+encodeURIComponent(b)) : alert('You are not on preview');})();">Share preview link</a></b></p>

A list of bugs, known issues, and improvements can be
[found and reported on Github](https://github.com/wellcometrust/wellcomecollection.org/issues?q=is%3Aopen+is%3Aissue+project%3Awellcometrust%2Fwellcomecollection.org%2F5+label%3Abug).