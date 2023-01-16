# selection.html/js Pages

`selection.html` provides a more complicated HTML page for building application pages. First it loads in the required JavaScript and assets, then creates a header. The body of the page is then composed of 3 sections: left, center, and right. Left and right are each designed to hold a vertical list of options with optional filters on top. The center section has a main preview section on top containing a content card and a buttons container, as well as, an option section for mini-picklists along its bottom.

## Included Scripts

In addition to `selection.js` an additional script `selection-pages.js` is also imported by default. The line between these scripts is currently muddy and needs to be cleaned up, but generally, `selection-pages.js` provides functions to populate the left and right selection columns and `selection.js` provides functions for other selection operations. These functions will all be described below.

## Provided Functions

### selection.js

#### deselect_all(primary_list=true)

Removes selection from all options in the given list.
- primary_list
  - boolean representing if this should work with the left list

#### select_all(primary_list=true)

Selects all options in the given list.
- primary_list
  - boolean representing if this should work with the left list

#### toggle_select(primary_list=true)

If any options are selected all options are deselected, otherwise all options are selected.
- primary_list
  - boolean representing if this should work with the left list

#### filter_by(filter, primary_list=true)

Selects options in a given list based on whether their values are contained in any of the given filters.
- filter
  - list of strings to filter with
- primary_list
  - boolean representing if this should work with the left list

#### toggle_menu(primary_list=true)

Shows/hides the option list on the given side. Primarily used in HTML for the toggle buttons.
- primary_list
  - boolean representing if this should work with the left list

#### enable_secondary_list()

The right list is hidden by default. This function is used to show that list.

#### Listeners

##### onkeydown

Listens for up/down arrow key presses, then moves the selected option in the left list accordingly.

##### onload

Checks for iOS user agents to make page adjustments, also populates contents_card and buttons_container.

### selection-pages.js

#### check_teams(teams, match_teams) 

Determines if any of the give teams in match_teams are in the given list of desired teams. Used for filtering match options.
- teams
  - array of strings of desired teams
- match_teams
  - array of strings of the current teams in a match

#### populate_matches(finals=true, complete=true, team_filter='', secondary=false)

Populates a given options list with matches based on given criteria.
- finals
  - boolean representing if finals matches should be included
- complete
  - boolean representing if matches should be grayed out when complete
- team_filter
  - array of strings of teams, used to filter matches to only those containing at least one of these teams
- secondary
  - boolean representing if the right list should be populated

#### populate_teams(minipicklist=true, complete=false, secondary=false)

Populates a given options list with teams based on given criteria.
- minipicklist
  - boolean representing if mini-picklists should be shown at the bottom of the page
- complete
  - boolean representing if teams should be grayed out when pit scouting is complete
- secondary
  - boolean representing if the right list should be populated

#### populate_keys(dal, results_only=false, exclude_strings=false)

Populates a given options list with keys based on given criteria. Also populates the right side with teams.
- dal
  - data abstraction layer to use for population
- results_only
  - boolean representing if only match results should be used
- exclude_strings
  - boolean representing if string values should be excluded from the options

#### populate_other(options)

Populates a given options list with an array of strings
- options
  - array of strings to use as list options

#### select_none()

Selects the first (blank) option in a dropdown filter.

#### add_dropdown_filter(filter_id, options, func, primary_list=true)

Adds a dropdown filter above a given options list.
- filter_id
  - id of the dropdown HTML element
- options
  - array of strings to use as dropdown options
- func
  - JavaScript called when an option is selected
- primary_list
  - boolean representing if this should be added to the left list

#### add_button_filter(filter_id, text, func, primary_list=true)

Adds a button above a given options list.
- filter_id
  - id of the button HTML element
- text
  - string to display on the button
- func
  - JavaScript called when an option is selected
- primary_list
  - boolean representing if this should be added to the left list

## List of Selection Pages

| script            | left type | right type | mini-picklist |
| ----------------- | --------- | ---------- | ------------- |
| coach.js          | match     |            |               |
| cycles.js         | custom    |            | x             |
| distro.js         | key       | team       |               |
| match-overview.js | match     |            |               |
| matches.js        | match     |            |               |
| multipicklists.js | teams     | match      |               |
| picklists.js      | teams     | match      |               |
| pits.js           | teams     |            |               |
| pivot.js          | key       | team       |               |
| plot.js           | key       | team       |               |
| ranker.js         | custom    |            |               |
| results.js        | custom    |            | x             |
| scatter.js        | key       | key        |               |
| sides.js          | team      | team       |               |
| teams.js          | team      |            | x             |
| users.js          | custom    |            |               |
| whiteboard.js     | match     |            |               |