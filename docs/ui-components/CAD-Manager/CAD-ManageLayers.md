---
layout: default
title: CAD Manager
nav_order: 9
has_children: true
nav_self_title: Manage Layers
---

# Manage Layers
{: .no_toc }
The Manage Layers allows you to easily control the visibility and colors of the DWG layers. 
{: .fs-6 .fw-300 }

## Core Features
{: .no_toc }
- List all the layers of a DWG file imported to Revit.
- Easily Show/hide any layer.
- Easily modify the color of any layer. 

## Table of contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Show/hide Layers

The CAD Manager provides a fast and user friendly way to show/hide layers of the DWG file imported to Revit.

![DiStem CAD Manager - Easily show/hide DWG layers step by step](../../../assets\images\CADManager\CAD-ShowHide.gif)  
<sub>Note: the version on the image may not reflect the latest version of the application.</sub>

## Change layer color

Click on the original color of the imported DWG and select another color.

![DiStem CAD Manager - Easily colorize DWG layers step by step](../../../assets\images\CADManager\CAD-Color.gif)  
<sub>Note: the version on the image may not reflect the latest version of the application.</sub>

### Search Layers

Use the searchbox to search by specifc layers.

![DiStem CAD Manager - Search layers](../../../assets\images\CADManager\CAD-Search.gif)  
<sub>Note: the version on the image may not reflect the latest version of the application.</sub>

## Align linked DWGs to a saved 2D UCS

Use **Move DWG to UCS** to align the saved 2D user coordinate system (UCS) in a linked DWG with Revit's internal coordinate system. CAD Manager moves and rotates each selected link in place so its saved UCS origin lines up with Revit's internal origin and its UCS X axis lines up with Revit's X axis.

1. In **Manage Layers**, select one or more linked DWG files in the tree.
2. Click **Move DWG to UCS** and confirm the move.
3. Review the result to see which links moved, were already aligned, or could not be moved.

The command uses each file's own saved UCS. It applies to linked DWGs with a 2D UCS. If a link is pinned, unpin it before retrying. Use Revit's **Undo** to reverse the move.

---

Let's go to the next tab to manage the CAD Tracing.
