<div class="wikidoc">

# Mailing list

When you begin development of code for Hydrodesktop, please sign up for the developer mailing list:

*   Sign up at: [https://lists.sdsc.edu/mailman/listinfo/his-developers](/wikipage?title=https%3a%2f%2flists.sdsc.edu%2fmailman%2flistinfo%2fhis-developers&referringTitle=Developer%20Documentation)
    *   or send a message to his-sysinfo-request (at) sdsc.edu with the subject help

Also, watch the codeplex discussions

# HydroDesktop Developer Documentation

*   [HydroDekstop Checking out the Trunk](/wikipage?title=HydroDekstop%20Checking%20out%20the%20Trunk&referringTitle=Developer%20Documentation)
*   [Hydrodesktop developing on a 64-bit OS](/wikipage?title=Hydrodesktop%20developing%20on%20a%2064-bit%20OS&referringTitle=Developer%20Documentation)
*   [HydroDesktop Object Model](/wikipage?title=HydroDesktop%20Object%20Model&referringTitle=Developer%20Documentation)
*   [HydroDesktop Database Abstraction Layer](/wikipage?title=HydroDesktop%20Database%20Abstraction%20Layer&referringTitle=Developer%20Documentation)
*   [HydroDesktop Web Service Components](/wikipage?title=HydroDesktop%20Web%20Service%20Components&referringTitle=Developer%20Documentation)
*   [HydroDesktop plug-in listing](/wikipage?title=HydroDesktop%20plug-in%20listing&referringTitle=Developer%20Documentation)
*   [Database schemas](/wikipage?title=Database%20schemas&referringTitle=Developer%20Documentation)
*   [Logging with Log4Net](/wikipage?title=Logging%20with%20Log4Net&referringTitle=Developer%20Documentation)
*   [Project Files](/wikipage?title=Project%20Files&referringTitle=Developer%20Documentation)
*   [Exporting to Text Files with the ImportExport Library.pdf](https://www.codeplex.com/Download?ProjectName=hydrodesktop&DownloadId=116838)
*   [HydroDesktop-Autobuild-Version-Number.pdf](https://www.codeplex.com/Download?ProjectName=hydrodesktop&DownloadId=602568)
*   [Create a New Release.docx](https://www.codeplex.com/Download?ProjectName=hydrodesktop&DownloadId=687392)

# coding practices

*   [HydroDesktop Good Coding Practices](/wikipage?title=HydroDesktop%20Good%20Coding%20Practices&referringTitle=Developer%20Documentation)
*   [Hydrodesktop Refactoring and Implementing Unit Tests](/wikipage?title=Hydrodesktop%20Refactoring%20and%20Implementing%20Unit%20Tests&referringTitle=Developer%20Documentation)
*   [HydroDesktop Building and Testing](/wikipage?title=HydroDesktop%20Building%20and%20Testing&referringTitle=Developer%20Documentation)

## Testing Procedures for HydroDesktop

*   [Testing procedures are available here](http://hydrodesktop.codeplex.com/wikipage?title=TestingProcedures)

## Creating Custom Extensions or Plugins for HydroDesktop

*   <span style="font-size:10pt">There are 7 simple steps to create a plugin or extension for HydroDesktop:</span>

1.  <span style="font-size:10pt">Download HydroDesktop and install it. It is preferable to have the latest version. You may already have it on your computer. Check the downloads page on this site.</span>
2.  <span style="font-size:10pt">In Visual Studio create a new project of type "Class Library"</span>
3.  <span style="font-size:10pt">Add references to the DotSpatial GIS libraries that are in your HydroDesktop folder. At a minimum you will need to add references to DotSpatial.Extensions and DotSpatial.Controls. </span>
4.  <span style="font-size:10pt">Set the output build path for your assembly to the folder for the plugins in your HydroDesktop directory. For real time debugging capabilities, you can also set the Start Action (in your project properties) to "Start external program" and choose your HydroDesktop executable to be the start up program.</span>
5.  <span style="font-size:10pt">Implement the class, 'Extension' in the main class of your extension.</span>
6.  <span style="font-size:10pt">Add code to the "Activate" and "Deactivate" methods in your class.</span>
7.  <span style="font-size:10pt">Do something cool. </span>

*   <span style="font-size:10pt">Somewhat more detailed steps are given together with an example plugin for importing a text file here:</span> [How to make a plugin.](http://download-codeplex.sec.s-msft.com/Download?ProjectName=hydrodesktop&DownloadId=707632)
*   A sample solution for the above tutorial is available here: [Hello World Data Importer](http://download-codeplex.sec.s-msft.com/Download?ProjectName=hydrodesktop&DownloadId=707633)
*   A very simple hello world sample plugin project with source code is here: [Hello HydroDesktop](http://download-codeplex.sec.s-msft.com/Download?ProjectName=hydrodesktop&DownloadId=707634)
*   Much of the power of a HydroDesktop plugin comes from using and accessing functions in the map environment. Go to the documentation page on [www.dotspatial.org](http://www.dotspatial.org) to learn more.

## HydroDesktop Coding Conventions

*   Please adhere to the coding conventions listed here when working on HydroDesktop:
*   [http://www.mapwindow.org/wiki/index.php/MapWindow6:CodeConventions](http://www.mapwindow.org/wiki/index.php/MapWindow6:CodeConventions)

## HydroModeler

*   HydroModeler is a plug-in to HydroDesktop that allows for component-based modeling of hydrologic systems that is being prototyped by researchers at the University of South Carolina. The emphasis of HydroModeler is on standards-based data transfer between the HIS and models using the Open Modeling Interface (OpenMI).  The motivation for HydroModeler is to provide an environment that supports community-based model development.  To learn more about HydroModeler, please see the HydroModeler help files installed with HydroDesktop or email Jon Goodall (goodall@cec.sc.edu). 

## Logos

*   December 2009 logos in PNG and PSD format. 
*   [Logo2.png](http://www.codeplex.com/download?ProjectName=hydrodesktop&DownloadId=97167)
*   [Logo2.psd](http://www.codeplex.com/download?ProjectName=hydrodesktop&DownloadId=97168)

## Quick Links

[Getting HydroDesktop](/wikipage?title=Getting%20HydroDesktop&referringTitle=Documentation), [Presentations and Publications](/wikipage?title=Presentations%20and%20Publications&referringTitle=Documentation), [Functional Specifications](/wikipage?title=Functional%20Specifications&referringTitle=Documentation), [Database Structure](/wikipage?title=Database%20Structure&referringTitle=Documentation), [Sample Data](/wikipage?title=Sample%20Data&referringTitle=Documentation), [Workshops and Training](/wikipage?title=Workshops%20and%20Training&referringTitle=Documentation), [Roadmap](http://hydrodesktop.codeplex.com/wikipage?title=HydroDesktop%201.3%20Roadmap), [Use Cases](/wikipage?title=Use%20Cases&referringTitle=Documentation), [Unit Tests](/wikipage?title=Unit%20Tests&referringTitle=Documentation), [HydroDesktop Testing Report](/wikipage?title=HydroDesktop%20Testing%20Report&referringTitle=Documentation)

## Documentation from Older Versions

*   [HydroDesktop_Quick_Start_Guide.pdf](http://download.codeplex.com/Download?ProjectName=hydrodesktop&DownloadId=356279) - With a 15-minute walkthrough, this document illustrates how to discover, access, visualize and export hydrologic time series data using HydroDesktop. If you are a new HydroDesktop user, read this guide to get started.
*   [Unpublished Web Services Tutorial.pdf](http://download-codeplex.sec.s-msft.com/Download?ProjectName=hydrodesktop&DownloadId=697507 "Unpublished Web Services Tutorial") - This tutorial will help you access web services from a HydroServer not registered with HIS Central. (also available as [.docx](http://download-codeplex.sec.s-msft.com/Download?ProjectName=hydrodesktop&DownloadId=697508))
*   [HydroDesktop Workshop Exercise](http://download.codeplex.com/Download?ProjectName=hydrodesktop&DownloadId=351650) - This more advanced exercise was developed by Tim Whiteaker and includes two parts - using HydroDesktop to search and download data, and also using the R plugin in HydroDesktop

## Plugins

*   [Graph View Plugin](/wikipage?title=Graph%20View%20Plugin&referringTitle=Documentation) documentation

## Project Files (dspx)

*   [Project Files](/wikipage?title=Project%20Files&referringTitle=Documentation)

# Automated Build artifacts

*   [Latest Hydrodestop Dev Project](http://hydro10.sdsc.edu:88/project.html?projectId=project2&tab=projectOverview)
*   [Hydrodestop 1.4 project](http://hydro10.sdsc.edu:88/project.html?projectId=project17&tab=projectOverview)
*   [DotSpatial](http://hydro10.sdsc.edu:88/project.html?projectId=project7&tab=projectOverview)

# Mac Build

*   [Building on HydroDesktop on Mono](/wikipage?title=Building%20on%20HydroDesktop%20on%20Mono&referringTitle=Developer%20Documentation)

# CZO Desktop Build

*   [Customization for CZO](/wikipage?title=Customization%20for%20CZO&referringTitle=Developer%20Documentation)

For coding conventions, please see the MapWindow conventions at [http://www.mapwindow.org/wiki/index.php/MapWindow6:CodeConventions](http://www.mapwindow.org/wiki/index.php/MapWindow6:CodeConventions).  

When you're ready to write help documentation, please review the instructions in Documentation\OnlineHelp folder in the repository.

# Search and Discovery Tool

Here is the source code for the Search and Discovery Tool that James Seppi developed and Zichuan Ye improved: [WFSTest.zip](https://www.codeplex.com/Download?ProjectName=hydrodesktop&DownloadId=171356)

# Logos and Icons

[HydroDesktop.ico](https://www.codeplex.com/Download?ProjectName=hydrodesktop&DownloadId=571889)

</div>