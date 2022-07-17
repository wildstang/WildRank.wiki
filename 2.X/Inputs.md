# Inputs and Elements

In WildRank 2 the input model has expanded from a basic function-based model to a class-based model. Each type of element or input that can be rendered by WildRank has its own class derivative of the Element class.

## Classes

#### Element


### Elements
#### PageFrame


#### ColumnFrame


#### Button
[[/assets/button.png]]

#### MultiButton
[[/assets/multibuttons.png]]


#### Card


#### StatusTile
[[/assets/status.png]]


#### Input


#### Option


### Options
#### DescriptiveOption


#### MatchOption



### Inputs
#### Checkbox
[[/assets/checkbox.png]]


#### Counter
[[/assets/counter.png]]


#### Cycler (Counter)


#### MultiCounter
[[/assets/multicounters.png]]


#### Entry
[[/assets/text-entry.png]]
[[/assets/number-entry.png]]
[[/assets/color-entry.png]]


#### Extended
[[/assets/extended.png]]


#### Slider (Entry)
[[/assets/slider.png]]


#### OptionedInput


### OptionedInputs
#### Select
[[/assets/selects.png]]


#### Dropdown
[[/assets/dropdown.png]]
[[/assets/dropdown-open.png]]


## Global Functions

#### touch_button(secondary)

Respond to a touch screen event from a Button.
- secondary
  - Boolean representing if this was a secondary click (right / hold).

#### increment(id, right, onincrement)

Increases the value of the given counter, descreases on right click.
- id
  - String ID of the counter.
- right
  - Boolean representing if this was a secondary click (right / hold)
- onincrement
  - Function to call when complete. 