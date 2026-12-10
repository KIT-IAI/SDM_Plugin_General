# Plugin Repository for KITModelViewer
[KITModelViewer](https://github.com/KIT-IAI/SDM_KITModelViewer) has a plugin mechanism that allows the development of own extensions.  
Some plugins are already included in the download archive of the KITModelViewer. One is the very simple [Hello World](https://github.com/KIT-IAI/SDM_Plugin_HelloWorld) example that shows the basic functionality of the plugin API and how to use it to access the internal database. Another one ist the [Python API Plugin](https://github.com/KIT-IAI/SDM_Plugin_Python) that  provides a simple Python API and allows to create own Python scripts that will be executed directly within the KITModelViewer.

Here you will find the [Plugin Feature Doucumentation](Plugin_Features.md)

## Overview of Plugins developed at [IAI-SDM](https://www.iai.kit.edu/english/groups_1055.php)

| Plugin Name          | Description                                |Language                                |
| :---                 | :---                                       |:---                                    |
| [Hello World](https://github.com/KIT-IAI/SDM_Plugin_HelloWorld) | Simple "Hello World" example for getting started with KITModelViewer plugin development | C++ |
| [Python API Plugin](https://github.com/KIT-IAI/SDM_Plugin_Python) | Plugin that provides a python API for the KITModelViewer | C++ |
| [Papermodel Generator](https://github.com/KIT-IAI/SDM_Plugin_Papermodel) | Generation of paper models for individual CityGML buildings | C++ |
| [Glaser Calc](https://github.com/KIT-IAI/SDM_Plugin_GlaserCalc) | Calculation of the Glaser diagram for individual IFC building elements | C++ |
| [Print 3D Model](https://github.com/KIT-IAI/SDM_Plugin_Print3DModel) | Preparation and checking of IFC models for 3D printing | C++ |
| [EnergyADE Enrichment](https://github.com/KIT-IAI/SDM_Plugin_EnergyADE_Enrichment) | Enrichment of CityGML building models for thermal simulation through the use of EnergyADE, using the [NaiS database](https://github.com/KIT-IAI/SDM_NaiS-DB) | C++ / C# |
| [IfcTruss](https://github.com/KIT-IAI/SDM_Plugin_IfcTruss) | Python plugin for the calculation of trusses based on IFC structural analysis elements | Python |
| [OSM BuildingCreator LoD1](https://github.com/KIT-IAI/SDM_Plugin_OSM_BuildingCreator_LoD1) | Creating 3D CityGML buildings LoD1 based on OpenStreetMap (OSM) | C++ |
| [OSM BuildingCreator](https://github.com/KIT-IAI/SDM_Plugin_OSM_BuildingCreator) | Creating 3D CityGML buildings LoD2 based on OpenStreetMap (OSM) | C++ |
| [ETHOS.BUILDA BuildingCreator](https://github.com/KIT-IAI/SDM_Plugin_ETHOS-BUILDA-BuildingCreator) | Creating 3D CityGML buildings based on [ETHOS.BUILDA](https://ethos-builda.fz-juelich.de/api/v8_20240916/swagger/) | C++ |
| [GlobalBuildingAtlas BuildingCreator](https://github.com/KIT-IAI/SDM_Plugin_GlobalBuildingAtlas-BuildingCreator) | Creating 3D CityGML buildings based on [GlobalBuildingAtlas](https://github.com/zhu-xlab/GlobalBuildingAtlas) | C++ |
| [Google 3D Tiles](https://github.com/KIT-IAI/SDM_Plugin_3DTiles) | Plugin for integrating Google Maps 3D Tiles | C++ |
| [PolyVR](https://github.com/KIT-IAI/SDM_Plugin_polyvr_client)<br>(coming soon) | Plugin for connecting to the scene authoring system [PolyVR](https://github.com/Victor-Haefner/polyvr) | C++ |
| [Solar Potential](https://github.com/KIT-IAI/SDM_Plugin_solarpotential)<br>(under development) | Calculating the solar potential for wall or roof surfaces based on different transposition modells | C++ |
| [CRREM Pathway](https://github.com/KIT-IAI/SDM_Plugin_crrem_pathway) | Tool for calculating the CREEM pathway of individual buildings, using the [NaiS database](https://github.com/KIT-IAI/SDM_NaiS-DB) | C++ |
| [OSM4UBEM_Analyzer](https://github.com/KIT-IAI/SDM_Plugin_OSM4UBEM_Analyzer) | Analysis of OSM building data for use in thermal building simulation | C++ |
| [EnergyPlus FMU Export](https://github.com/KIT-IAI/SDM_Plugin_EnergyPlus_FMU_Export) | Export of CityGML EnergyADE building models as EnergyPlus Functional Mock-up Unit | C++ |
| [CityGML Building Property Editor](https://github.com/KIT-IAI/SDM_Plugin_Building_Property_Editor) | Python plugin for editing the properties of CityGML buildings or building parts | Python |
| [MCP Server](https://github.com/KIT-IAI/SDM_Plugin_MCP_Server) (under development) | Provides AI assistants with access to building models and object properties via the Model Context Protocol (MCP) | C++ |

## Plugin installation

KITModelViewer plugins available on GitHub can be downloaded as a zip archive in the corresponding GitHub project.
In the main menu, under <kbd>Plugin</kbd>, there is a menu item <kbd>Installing Plugin</kbd>. For manual installation, copy the complete folder within the plugin archive into the “plugins” folder of the KITModelViewer directory.

## Plugin developement
Two APIs are available for the KITModelViewer. One is a [Python API](https://github.com/KIT-IAI/SDM_Plugin_Python) for the rapid development of compact scripts to evaluate the imported data or for the development of more complex Python plugins with integration of external modules. The Python Plugin is available as open source and is realized as a plugin based on the C++ plugin SDK.
For more experienced developers with C++ knowledge, a [plugin SDK](https://github.com/KIT-IAI/SDM_Plugin_SDK) is available that provides full access to the internal data structures and functionalities.
