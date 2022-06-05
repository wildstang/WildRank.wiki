# selection.html/js Pages

`selection.html` provides a more complicated HTML page for building application pages. First it loads in the required JavaScript and assets, then creates a header. The body of the page is then composed of 3 sections: left, center, and right. Left and right are each designed to hold a vertical list of options with optional filters on top. The center section has a main preview section on top containing a content card and a buttons container, as well as, an option section for mini-picklists along its bottom.

## Included Scripts

In addition to `selection.js` an additional script `selection-pages.js` is also imported by default. The line between these scripts is currently muddy and needs to be cleaned up, but generally, `selection-pages.js` provides functions to populate the left and right selection columns and `selection.js` provides functions for other selection operations. These functions will all be described below.

## Provided Functions



## List of Selection Pages

| script            | left type | right type | mini-picklist |
| coach.js          | match     |            |               |
| distro.js         | key       | team       |               |
| match-overview.js | match     |            |               |
| matches.js        | match     |            |               |
| picklists.js      | custom    |            |               |
| pits.js           | teams     |            |               |
| pivot.js          | key       | team       |               |
| plot.js           | key       | team       |               |
| ranker.js         | custom    |            |               |
| results.js        | custom    |            | x             |
| sides.js          | team      | team       |               |
| teams.js          | team      |            | x             |
| users.js          | custom    |            |               |
| whiteboard.js     | match     |            |               |