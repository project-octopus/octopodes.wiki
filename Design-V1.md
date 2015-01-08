Simplified fixtures example:

    {                                                                           
      "docs": [
        {
          "@id": "works/1",
          "@type": "CreativeWork"
        },
        {
          "@id": "webpages/1",
          "@type": "WebPage",
          "hasPart": [
            {
              "@id": "works/1/mediaobject/1",
              "@type": "MediaObject",
              "contentUrl" : "http://...",
              "encodesCreativeWork": "works/1"
            }
          ]
        }
      ]
    }