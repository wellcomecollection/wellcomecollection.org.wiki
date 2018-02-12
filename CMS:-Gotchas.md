# Gotchas, TODOs considerations, and general info

## Image embedding / metadata

It's annoying, but when you add an image, if you change it's metadata, you then need to re-embed  it into the content for those changes to take affect. This applies to `alt` and `copyright` (⬅️ applies to the [attribution we give to these images](https://github.com/wellcometrust/wellcomecollection.org/wiki/CMS:-Images#attribution-copyright)). 

![Re-embed image into Prismic](https://user-images.githubusercontent.com/31692/34712269-25ea539e-f51a-11e7-8e1e-559e4c708799.gif)

This is something the Prismic are looking into as it's not just us who have mentioned it.

### Solutions?
A solution could be to create a custom type image, which stores the information in a more structured way (mimicking [https://s3-eu-west-1.amazonaws.com/tzitzit.wellcomecollection.org/index.html](Tzitzit)) - the problem here is that Prismic doesn't have a way to "create-new-and-embed" - meaning you would have to create all your images outside of the content you're creating, and then embed them, which, for some, is definitely not the process. It is also not massively intrinsic as that's not how other systems work (probably for good reason). We could talk to the content team to see if this would be viable / less painful than the current work around?

---

##  Why doesn't my {custom_type} series work (e.g. webcomic: Body Squabbles)?
The reason being is that Prismic's query API doesn't support an `OR` predicate, or similar, combined with the fact that you have to be hyper-specific about which field you are querying. 

In the case of `/series/{id}` e.g. [Graphic galleries](https://wellcomecollection.org/series/Wd3yTScAACYawkVP) - you would expect [this](https://preview.wellcomecollection.org/series/Wd8Y7ScAAImix1pd) to work (that's the ID of body squabbles), but because the query is for `my.articles.series.series` specifically, `my.webcomics.series.series` doesn't get found when matched.

 ### Solutions?
We could have something appended in the query asking for a specific type e.g. `/series/Wd3yTScAACYawkVP?custom_type=webcomics` or `/series/webcomics/Wd3yTScAACYawkVP`.

Another solution, if we did not want to surface this to the user, we could do two queries to Prismic and append them but take the performance hit.

The first part of the first solution avoids any perf hit, and keeps the URL relatively tidy (we can remove the query later, but it will also work if it is still there).

_Please note:_ none of the solutions above address if we would like to have a query for multiple custom types of the same series e.g. webcomics and events in Body Squabbles, this is still not a solution... see [Querying](#Querying) for more details. 

---

## Linked / relational content and `fetchLinks`

There are two things that have caught us up before:

* [A list of property types that you can and cannot fetch is here](https://prismic.io/docs/javascript/query-the-api/fetch-linked-document-fields)
* Not confirmed, but through practise it seems you cannot fetch links of links e.g. if you have an article, with a linked creator, who has a linked job, you cannot fetch `article.creator.job`.

---

## Querying

As seen above - there is some restrictions and considerations to think of, especially around work that involves multiple `custom_types` e.g. `events` & `articles`.

So when we talk about relational content, and thinking of using Prismic, it would be great to be very clear of what we can and cannot do. I'm thinking about Season work here.

On that note, a solution to this would be to use Prismic as a source of truth for the data, and pump that into an index we then use for querying / listing content.

---

## Import / export (reindexing)

Just a note to say we probably need a way of exporting => remapping => importing that is at least reviewable and testable.

A few gotchas I've discovered here:
* You cannot change a document's `type`
* If you import a document that is new e.g. doesn't have a `first_published_date`, it will be null. This has made it hard to import data that was created after the use of Prismic as you can only [order by multiple fields in a fallback manor](https://prismic.io/docs/javascript/query-the-api/order-your-results#4_0-order-by-multiple-fields) - so archive content should be fine as we can create a new field `archivedPublishedDate` or something then order by `[my.custom_type.first_published_date, my.custom_type.archivedPublishedDate]`.

---

## Authors as `Group`s, not `Slice`s

We cannot query `Slice` properties, so we currently query for content created / contributoed towards someone e.g. `/author/{id}` will not work. Considerations raised in the series querying above here will apply.

This is actually more of a `TODO` than anything, and will require some work around import / export (reindexing) above.

---
  
  