Creative Work
============
* URL - `url` (required) `URL`
* Title - `name` (recommended) (could be derived from URL look-up) `TEXT`
* Creator - `creator` (recommneded) `TEXT`
* License - `license` (recommended) `TEXT`
* Media File - `contentUrl` (recommended) `URL`

Web Page
============
* Web Page URL - `url` (required) `URL`
* Title of Web Page - `name` (could be derived from URL look-up) `TEXT`

A Web Page may have one or more embedded `MediaObject` documents:

* Media File - `contentUrl` (required) `URL`
* Original Work - 'encodesCreativeWork` (required) `Foreign Key`
* Title - `name` (should be the same as the original work) `TEXT`

The media object could optionally record additional information:
* Link to original work - `isBasedOnUrl` (recommended) `URL`
* Credit for the original work - `creator` (recommended) `URL`
* License for the re-use - `license` (recommended) `TEXT`
* Relationship to the original - `?` (e.g., "cropped") `TEXT`

Review Information
==================

Each time a work or re-used is entered or reveiwed, we capture the following information from the submitter:

* Reviewer - `reviewedBy` (required) `Person`
* Review Date - `lastReviewed` (required) `Date`

Other possible questions:

* What is the title of the work?
* Who is the creator of the work?
* Who is the rightsholder for the work (if different from creator)?
* What is the original URL of the work?
* What license is the work available under?
* What web page did you find the work on?
* What is the URL of the media file (e.g., JPG, PNG) for the work on the page?
* What format is the media file?
* How does the web page credit the creator of the work?
* What license does the web page assign to the work?
* How does the web page link back to the original work?
* Description
* What is the title of the web page?