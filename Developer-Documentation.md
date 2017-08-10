<div class="wikidoc">

# Mailing list

When you begin development of code for Hydrodesktop, please sign up for the developer mailing list:

*   Sign up at: [https://lists.sdsc.edu/mailman/listinfo/his-developers](https://lists.sdsc.edu/mailman/listinfo/his-developers)
    *   or send a message to his-sysinfo-request (at) sdsc.edu with the subject help

Also, watch the codeplex discussions

# HydroDesktop Developer Documentation

*   [HydroDekstop Checking out the Trunk](https://github.com/CUAHSI/HydroDesktop/wiki/HydroDekstop-Checking-out-the-Trunk)
*   [Hydrodesktop developing on a 64-bit OS](https://github.com/CUAHSI/HydroDesktop/wiki/Hydrodesktop-developing-on-a-64-bit-OS)
*   [HydroDesktop Object Model](https://github.com/CUAHSI/HydroDesktop/wiki/HydroDesktop-Object-Model)
*   [HydroDesktop Database Abstraction Layer](https://github.com/CUAHSI/HydroDesktop/wiki/HydroDesktop-Database-Abstraction-Layer)
*   [HydroDesktop Web Service Components](https://github.com/CUAHSI/HydroDesktop/wiki/HydroDesktop-Web-Service-Components)
*   [HydroDesktop plug-in listing](https://github.com/CUAHSI/HydroDesktop/wiki/HydroDesktop-plug-in-listing)
*   [Database schemas](https://github.com/CUAHSI/HydroDesktop/wiki/Database-Structure-&-Schema)
*   [Logging with Log4Net](https://github.com/CUAHSI/HydroDesktop/wiki/Logging-with-Log4Net)
*   [Project Files](https://github.com/CUAHSI/HydroDesktop/wiki/HydroDesktop-Project-Files)
*   [Exporting to Text Files with the ImportExport Library.pdf](https://github.com/CUAHSI/HydroDesktop/raw/master/docs/Developer%20Documentation_Exporting%20to%20Text%20Files%20with%20the%20ImportExport%20Library.pdf?raw=true)
*   [HydroDesktop-Autobuild-Version-Number.pdf](https://github.com/CUAHSI/HydroDesktop/blob/master/docs/Developer%20Documentation_HydroDesktop-Autobuild-Version-Number.pdf?raw=true)
*   [Create a New Release.docx](https://github.com/CUAHSI/HydroDesktop/blob/master/docs/Developer%20Documentation_Create%20a%20New%20Release.docx?raw=true)

# coding practices

*   [HydroDesktop Good Coding Practices](https://github.com/CUAHSI/HydroDesktop/wiki/HydroDesktop-Good-Coding-Practices)
*   [Hydrodesktop Refactoring and Implementing Unit Tests](https://github.com/CUAHSI/HydroDesktop/wiki/Hydrodesktop-Refactoring-and-Implementing-Unit-Tests)
*   [HydroDesktop Building and Testing](https://github.com/CUAHSI/HydroDesktop/wiki/HydroDesktop-Building-and-Testing)

## Testing Procedures for HydroDesktop

*   [Testing procedures are available here](https://github.com/CUAHSI/HydroDesktop/wiki/HydroDesktop-Testing-Procedures)

## Creating Custom Extensions or Plugins for HydroDesktop

*   <span style="font-size:10pt">There are 7 simple steps to create a plugin or extension for HydroDesktop:</span>

1.  <span style="font-size:10pt">Download HydroDesktop and install it. It is preferable to have the latest version. You may already have it on your computer. Check the downloads page on this site.</span>
2.  <span style="font-size:10pt">In Visual Studio create a new project of type "Class Library"</span>
3.  <span style="font-size:10pt">Add references to the DotSpatial GIS libraries that are in your HydroDesktop folder. At a minimum you will need to add references to DotSpatial.Extensions and DotSpatial.Controls. </span>
4.  <span style="font-size:10pt">Set the output build path for your assembly to the folder for the plugins in your HydroDesktop directory. For real time debugging capabilities, you can also set the Start Action (in your project properties) to "Start external program" and choose your HydroDesktop executable to be the start up program.</span>
5.  <span style="font-size:10pt">Implement the class, 'Extension' in the main class of your extension.</span>
6.  <span style="font-size:10pt">Add code to the "Activate" and "Deactivate" methods in your class.</span>
7.  <span style="font-size:10pt">Do something cool. </span>

*   <span style="font-size:10pt">Somewhat more detailed steps are given together with an example plugin for importing a text file here:</span> [How to make a plugin.](https://github.com/CUAHSI/HydroDesktop/blob/master/docs/Documentation_HydroDesktop%20How%20to%20make%20a%20Plugin.pdf?raw=true)
*   A sample solution for the above tutorial is available here: [Hello World Data Importer](https://github.com/CUAHSI/HydroDesktop/blob/master/docs/Documentation_HelloWorldHydroDesktop.zip?raw=true)
*   A very simple hello world sample plugin project with source code is here: [Hello HydroDesktop](https://github.com/CUAHSI/HydroDesktop/blob/master/docs/Documentation_HelloHydroDesktop.zip?raw=true)
*   Much of the power of a HydroDesktop plugin comes from using and accessing functions in the map environment. Go to the documentation page on [www.dotspatial.org](http://www.dotspatial.org) to learn more.

## HydroDesktop Coding Conventions

*   Please adhere to the coding conventions listed here when working on HydroDesktop:
*   [http://www.mapwindow.org/wiki/index.php/MapWindow6:CodeConventions](http://www.mapwindow.org/wiki/index.php/MapWindow6:CodeConventions)

## HydroModeler

*   HydroModeler is a plug-in to HydroDesktop that allows for component-based modeling of hydrologic systems that is being prototyped by researchers at the University of South Carolina. The emphasis of HydroModeler is on standards-based data transfer between the HIS and models using the Open Modeling Interface (OpenMI).  The motivation for HydroModeler is to provide an environment that supports community-based model development.  To learn more about HydroModeler, please see the HydroModeler help files installed with HydroDesktop or email Jon Goodall (goodall@cec.sc.edu). 

## Logos

*   December 2009 logos in PNG and PSD format. 
*   [Logo2.png](https://github.com/CUAHSI/HydroDesktop/blob/master/docs/Documentation_Logo2.png?raw=true)
*   [Logo2.psd](https://github.com/CUAHSI/HydroDesktop/blob/master/docs/Documentation_Logo2.psd?raw=true)

## Quick Links

[Getting HydroDesktop](/https://github.com/CUAHSI/HydroDesktop/wiki/Getting-HydroDesktop), [Presentations and Publications](https://github.com/CUAHSI/HydroDesktop/wiki/Presentations-and-Publications), [Functional Specifications](https://github.com/CUAHSI/HydroDesktop/wiki/Functional-Specifications), [Database Structure & Schema](https://github.com/CUAHSI/HydroDesktop/wiki/Database-Structure-&-Schema), [Sample Data](https://github.com/CUAHSI/HydroDesktop/wiki/Sample-Data), [Workshops and Training](https://github.com/CUAHSI/HydroDesktop/wiki/Workshops-and-Training), [Roadmap](https://github.com/CUAHSI/HydroDesktop/wiki/Roadmap), [Use Cases](https://github.com/CUAHSI/HydroDesktop/wiki/Use-Cases), [Unit Tests](https://github.com/CUAHSI/HydroDesktop/wiki/Unit-Tests), [HydroDesktop Testing Report](https://github.com/CUAHSI/HydroDesktop/wiki/HydroDesktop-Testing-Report)

## Documentation from Older Versions

*   [HydroDesktop_Quick_Start_Guide.pdf](https://github.com/CUAHSI/HydroDesktop/blob/master/docs/Documentation_HydroDesktop_Quick_Start_Guide_1.4.pdf?raw=true) - With a 15-minute walkthrough, this document illustrates how to discover, access, visualize and export hydrologic time series data using HydroDesktop. If you are a new HydroDesktop user, read this guide to get started.
*   [Unpublished Web Services Tutorial.pdf](https://github.com/CUAHSI/HydroDesktop/blob/master/docs/Documentation_Unpublished_Web_Services_Tutorial_1.5.pdf?raw=true) - This tutorial will help you access web services from a HydroServer not registered with HIS Central. (also available as [.docx](https://github.com/CUAHSI/HydroDesktop/blob/master/docs/Documentation_Unpublished_Web_Services_Tutorial_1.5.docx?raw=true))
*   [HydroDesktop Workshop Exercise](https://github.com/CUAHSI/HydroDesktop/blob/master/docs/Home_HydroDesktop%20Workshop%20-%20Jacob's%20Well.pdf?raw=true) - This more advanced exercise was developed by Tim Whiteaker and includes two parts - using HydroDesktop to search and download data, and also using the R plugin in HydroDesktop

## Plugins

*   [Graph View Plugin](https://github.com/CUAHSI/HydroDesktop/wiki/Graph-View-Plugin) documentation

## Project Files (dspx)

*   [Project Files](https://github.com/CUAHSI/HydroDesktop/wiki/HydroDesktop-Project-Files)

# Automated Build artifacts

*   [Latest Hydrodestop Dev Project](http://hydro10.sdsc.edu:88/project.html?projectId=project2&tab=projectOverview)
*   [Hydrodestop 1.4 project](http://hydro10.sdsc.edu:88/project.html?projectId=project17&tab=projectOverview)
*   [DotSpatial](http://hydro10.sdsc.edu:88/project.html?projectId=project7&tab=projectOverview)

# Mac Build

*   [Building on HydroDesktop on Mono](https://github.com/CUAHSI/HydroDesktop/wiki/Building-on-HydroDesktop-on-Mono)

# CZO Desktop Build

*   [Customization for CZO](/wikipage?title=Customization%20for%20CZO&referringTitle=Developer%20Documentation)

For coding conventions, please see the MapWindow conventions at [http://www.mapwindow.org/wiki/index.php/MapWindow6:CodeConventions](http://www.mapwindow.org/wiki/index.php/MapWindow6:CodeConventions).  

When you're ready to write help documentation, please review the instructions in Documentation\OnlineHelp folder in the repository.

# Search and Discovery Tool

Here is the source code for the Search and Discovery Tool that James Seppi developed and Zichuan Ye improved: [WFSTest.zip](https://github.com/CUAHSI/HydroDesktop/blob/master/docs/Developer%20Documentation_WFSTest.zip?raw=true)

# Logos and Icons

[HydroDesktop.ico](https://github.com/CUAHSI/HydroDesktop/blob/master/docs/Developer%20Documentation_HydroDesktop.ico?raw=true)

</div>