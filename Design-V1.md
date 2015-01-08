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

### Views

The current views are possible using this schema:

* Count number of creative works
* Count number of web pages
* Count total number of edits
* List all domains for works or web pages (ignoring media files for the moment)
* List all works or webpages on a particular domain
* List everything on a particular web page
* List all related webpages and media files for a particular work

### Versioning

When a document is changed, we first save the current representation into a new document marked with a version number, and then save the new document. Most views will simply filter out any documents with the version marking, but history views can be keyed to these markings.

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