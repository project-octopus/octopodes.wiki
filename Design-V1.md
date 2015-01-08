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