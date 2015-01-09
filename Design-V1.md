### Documents

Provenance information is stored in a single CouchDB database. There are two basic document types, `CreativeWork` and `WebPage`. Each webpage may encapsulate one or more `MediaObject` files that represent a work.

Each document is equivalent to its Schema.org counterpart. For simplicity, relevant properties such as `name`, `creator`, `license`, etc. are not included in the example:

    {                                                                           
      "docs": [
        {
          "_id": "document_1",
          "@id": "works/1",
          "@type": "CreativeWork",
          "url": "http://..."
        },
        {
          "_id": "document_2",
          "@id": "webpages/1",
          "@type": "WebPage",
          "hasPart": [
            {
              "@id": "works/1/mediaobject/1",
              "@type": "MediaObject",
              "contentUrl" : "http://...",
              "encodesCreativeWork": "works/1"
            }
          ],
          "url": "http://..."
        }
      ]
    }

Each document will also carry a timestamp and the identity of the user who made the edit. There are two additional document types (not shown), `User` for a user's public profile, and `Identity` for a user's private info/password.

#### Discussion

It may be desirable to wrap each `MediaObject` in an additional `CreativeWork` so that another layer of information can be represented.

### Views

The current views are available using this schema:

* Total number of creative works
* Total number of web pages
* Total number of edits
* All domains for works or web pages (ignoring media files for the moment)
* All works or webpages on a particular domain
* Everything on a particular web page
* All related webpages and media files for a particular work
* All edits for a particular work or webpage
* All edits by a particular user

### Versioning

When a document is changed, we first archive the current representation by making a copy marked with a version number, and then inserting the new document. Most views will simply filter out any documents with the version marking, but history views can be keyed to these markings.

    {                                                                           
      "docs": [
        {
          "_id": "document_1",
          "@id": "works/1",
          "@type": "CreativeWork",
          "name": "NEW TITLE",
          "url": "http://..."
        },
        {
          "_id": "document_1::v1",
          "@id": "works/1",
          "@type": "CreativeWork",
          "name": "OLD TITLE",
          "url": "http://..."
        }
      ]
    }