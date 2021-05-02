Scouting configurations inputs can be edited in `/config/scout-config.json` or the web app's config generator. The configuration file is organized as a JSON object containing lists with an object for each mode, containing its pages, columns, and inputs for each year. New configurations may be created with the built in config generator, they may be applied to the current config in localStorage or downloaded to a file.

Inputs consist of:
- Checkbox
- Counter
- Selection
- Dropdown
- String (one-line text)
- Number
- Text (multi-line)

#### Mode Object
```
"name":    "Mode Name",
"id":      "mode_id",
"pages":   []
```

#### Page Object
```
"name":    "Page Name",
"short":   "Page",
"id":      "page_id",
"columns": []
```

#### Column Object
```
"name":    "Column Name",
"id":      "column_id",
"inputs":  []
```

#### Input Object
```
"name":    "Input Name",
"id":      "input_id",
"type":    "input_type",   # checkbox, dropdown, select, string, number, text, counter
"options": [],             # Only required for dropdowns and selects, [min, max] for number
"default": "Default Value"
```