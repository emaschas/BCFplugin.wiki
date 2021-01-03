# Summary

- [BCF Files](https://github.com/emaschas/BCFplugin/wiki#BCF-Files)
- [Navisworks BCFplugin overview](https://github.com/emaschas/BCFplugin/wiki#Navisworks-BCFplugin-overview)
- [Installation](https://github.com/emaschas/BCFplugin/wiki#installation)
- [User manual](https://github.com/emaschas/BCFplugin/wiki#User-manual)

# BCF Files
**BIM Collaboration Format** (BCF) allows different BIM applications to communicate model-based issues with each other by leveraging IFC models that have been previously shared among project collaborators.<br/>
More specifically, BCF works by transferring XML formatted data, which is contextualized information about an issue or problem directly referencing a view, captured via PNG and IFC coordinates, and elements of a BIM, as referenced via their IFC GUIDs, from one application to another.<br/>
BCF files contain the issues or problems (deisgnated as topics" but not the BIM model itself.

## References
__Description of BCF files and their usage :__<br/>
<https://technical.buildingsmart.org/standards/bcf>

__The BCF file schema is detailed in :__<br/>
<https://github.com/buildingSMART/BCF-XML/tree/master/Documentation>

# Navisworks BCFplugin overview

This developpement is a NAVISWORKS plugin that reads and displays the Topics and Comments of BCF files.

In addition, the BCF topics can be exported as Navisworks viewpoints to make them accessible with Navisworks Freedom.

## Compatibility

This plugin can be used with :

- Navisworks Simulate 2021
- Navisworks Manage 2021

**Warning:** Navisworks Freedom does not support plugins.

It is available in English and French. <i>Translators are welcome !</i>

## Screenshot

![Screenshot](https://github.com/emaschas/BCFplugin/blob/main/Screenshot.png)

# Installation

1. Download the .msi file from [Releases](https://github.com/emaschas/BCFplugin/releases).
2. Double click on it (admin rights are not required).
3. Start Navisworks Manage or Navisworks Simulate and select the "BCF" tab.
4. Click on "Show" (first button).

# User manual

## Show the BCF panel
<img src="https://github.com/emaschas/BCFplugin/blob/main/Images/BCF.png" width='32' height='32'/>
Use the first button ("Show") to show the BCF panel.<br/>
This panel can be docked on one of the sides of the Navisworks window by dragging it to the desired location.

## Load a BCF file

<img src="https://github.com/emaschas/BCFplugin/blob/main/Images/BCFload.png" width='32' height='32'/>
Use the second button ("Load") to load a BCF file in the panel.<br/>
This will remove the previous data from the panel.<br/>
The tree shows the Name of the file, the Topics and their Comments.<br/>
Click on any line to see its details and the picture of the related viewpoint (if provided in the file).<br/>
Double click on the picture to move the camera to that viewpoint.

## Append a BCF file

<img src="https://github.com/emaschas/BCFplugin/blob/main/Images/BCFappend.png" width='32' height='32'/>
Use the third button ("Append") to add the content of an additional file in the panel without remove the previous ones.

## Export BCF Topics as Navisworks Viewpoints

<img src="https://github.com/emaschas/BCFplugin/blob/main/Images/BCFexport.png" width='32' height='32'/>
Use the fourth button ("Export") to convert all the BCF topics into Navisworks Viewpoints.<br/>
You can then save the file in NWD format and share both the model and the topics with Navisworks Freedom users.
