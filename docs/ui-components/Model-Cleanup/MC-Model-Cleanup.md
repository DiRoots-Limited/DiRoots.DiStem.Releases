---
layout: default
title: Model Cleanup
nav_order: 5
nav_sections:
  - title: "Select items"
    anchor: select-items
  - title: "Clean All"
    anchor: clean-all
  - title: "Clean"
    anchor: clean
---

# Model Cleanup
{: .no_toc }
The Model Cleanup allows you to quickly batch delete Views, Schedules, Sheets, View Templates, Filters, Links, Imports, Images, Families and Other Styles from your Revit Models. Easily select the elements you want to remove and remove them all with a single click.
{: .fs-6 .fw-300 }

## Core Features
{: .no_toc }
- batch delete Views, Schedules, Sheets, View Templates, Filters, Links, Imports, Images, Families and Other Styles.
- Manage only items not used in the model.
- Supress non-critical warning messages.
- Deep Clean inside Families.

## Table of contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Select items 

Use the checkboxes in the left-hand menu to manage the type of items to be cleaned.

![DiStem Model Cleanup - choose items to be cleaned](../../../assets\images\ModelCleanup\MC-SelectItems.gif)  
<sub>Note: the version on the image may not reflect the latest version of the application.</sub>

### Navigation to select the items

1. Use the search box to search for specific items.

2. Right-clicking can expand and collapse the item tree, as well as hide unselected items.

![DiStem Model Cleanup - navigation](../../../assets\images\ModelCleanup\MC-Navigation.gif)  
<sub>Note: the version on the image may not reflect the latest version of the application.</sub>

### Delete unplaced rooms and spaces

1. In **Cleanup scope**, select **Rooms**, **Spaces**, or both.
2. Keep **Include used elements** cleared to see only unplaced rooms and spaces. Entries appear as `Number - Name`. A section is hidden if it has no unplaced items.
3. Check the entries you want to delete. Click **Clean**, review the selected items, and type `DELETE` to confirm.

A placed room or space that is not enclosed still counts as used. Selecting **Include used elements** also shows placed rooms and spaces, including those that are not enclosed.

### Filter

#### Show unused only

Select this option to show only the items that are not being used in the model, so you can be sure not to delete elements in use.

#### Hide unchecked items

To make it clearer which elements are to be cleared in bulk, select this option to view only the items that have already been selected.

![DiStem Model Cleanup - filter](../../../assets\images\ModelCleanup\MC-Filter.gif)  
<sub>Note: the version on the image may not reflect the latest version of the application.</sub>

### Options

#### Supress non-critical warning messages

By selecting this option, the Model Cleanup tool will suppress non-critical Revit messages. Only essential messages will be displayed.

#### Deep Clean inside Families

By selecting this option, the tool will clean unused elements inside the selected Families, but the selected Families will not be deleted.

![DiStem Model Cleanup - options](../../../assets\images\ModelCleanup\MC-Options.gif)  
<sub>Note: the version on the image may not reflect the latest version of the application.</sub>

---

## Clean All

If you want to use the Clear All tool, select the “Only show unused” option to clear them in bulk.

![DiStem Model Cleanup - Clean All](../../../assets\images\ModelCleanup\MC-CleanAll.gif)  
<sub>Note: the version on the image may not reflect the latest version of the application.</sub>

## Clean

Select the elements you want and click on “Clear”. Then check the selected elements and type “DELETE” to clear them.

![DiStem Model Cleanup - Clean](../../../assets\images\ModelCleanup\MC-Clean.gif)  
<sub>Note: the version on the image may not reflect the latest version of the application.</sub>

---

If you want to find out more about Model Cleanup and explore detailed tutorials on how to use it, visit our YouTube channel. There, you'll find a series of videos that can help answer questions and improve your knowledge. Be sure to check it out and subscribe to keep up to date with our news and tips!
 
[DiRoots Channel](https://www.youtube.com/@DiRootsNews){: .btn .btn-di-orange }