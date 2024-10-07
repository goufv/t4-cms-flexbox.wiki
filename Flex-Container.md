# Flex Container

A flex container is a container that can be used to arrange its child elements in a row or a column.

A flexbox container is required

# How to set up

## Enable content types on section

<img src="enable-section.png">

## Add Flex Container to Content

<img src="new-container.png">

## Add Flex Container Close

Close the container with a 'Flex Container Close' content type.

<img src="container-close.png"> 

## Add Flex Item

Add a new flex item and when done, move to 'within' the container.

<img src="flex-item-move.gif">


# Container Controls

What are all these container options?

<img src="flex-container-options.png">


| Property Name | Type | Mandatory | Description |
|---------------|------|-----------|-------------|
| ct_justifyContent | Reference List | Yes | Defines how flex items are aligned along the main axis of the container |
| ct_alignItems | Reference List | Yes | Specifies how flex items are aligned along the cross axis of the container |
| ct_flexDirection | Reference List | Yes | Establishes the main axis, determining the direction flex items are placed in the container |
| ct_flexWrap | Reference List | Yes | Controls whether flex items are forced onto a single line or can wrap onto multiple lines |
| ct_alignContent | Reference List | No | Aligns a flex container's lines within when there is extra space in the cross-axis |
| ct_gap | Range | No | Sets the gap between flex items in both row and column directions simultaneously |
| ct_rowGap | Range | No | Specifies the size of the gap between rows in the flex container |
| ct_columnGap | Range | No | Defines the size of the gap between columns in the flex container |
| ct_padding | Range | No | Sets the padding area on all four sides of the flex container |
| ct_borderWidth | Range | No | Determines the width of the border around the flex container |
| ct_borderColor | Color Picker | No | Specifies the color of the border around the flex container |
| ct_backgroundColor | Color Picker | No | Sets the background color of the flex container |
| ct_width | Range | Yes | Defines the width of the flex container, crucial for determining the layout space |
| ct_height | Range | Yes | Sets the height of the flex container, important for vertical space allocation |
| ct_css | Text | No | Custom CSS for the container |

### Reference List

(*) Selected

| Property Name | Options | t4 List Name | ID
|---------------|---------|---|---|
| ct_justifyContent | - flex-start<br>- flex-end<br>- center<br>- space-between<br>- space-around<br>- space-evenly | flex_container_justifyContent
| ct_alignItems | - stretch<br>- flex-start<br>- flex-end<br>- center<br>- baseline | flex_container_alignItems | 183
| ct_flexDirection | - row (*)<br>- row-reverse<br>- column<br>- column-reverse | flex_container_flexDirection | 184
| ct_flexWrap | - nowrap (*)<br>- wrap<br>- wrap-reverse | flex_container_flexWrap
| ct_alignContent | - stretch (*)<br>- flex-start<br>- flex-end<br>- center<br>- space-between<br>- space-around | flex_container_alignContent



