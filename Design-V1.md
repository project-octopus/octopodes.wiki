Simplified fixtures example:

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