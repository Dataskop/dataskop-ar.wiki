## Contents

1. [Dictionary](https://github.com/Dataskop/dataskop-ar/wiki/Unity-Project#dictionary)
2. [Folder Structure](https://github.com/Dataskop/dataskop-ar/wiki/Unity-Project#folder-structure)
3. [Scene Structure](https://github.com/Dataskop/dataskop-ar/wiki/Unity-Project#world-scene-structure)
4. [Prefabs & Scriptable Objects](https://github.com/Dataskop/dataskop-ar/wiki/Unity-Project#prefabs--scriptable-objects)

## Dictionary

As there are some words reused multiple times across the projects it will be helpful to have a reference as to what they refer to.

### Data

#### Project

A project contains information about which attributes should be available and which visualizations they support.

#### Device

Multiple Measurement Definitions form a device at a single point in world. Imagine a real world device with multiple sensors in it.

#### Measurement Definition

A definition for all measurements coming from a sensor. This contains one or more Measurement Result Ranges which hold multiple Measurements.


#### Measurement

A single measurement that contains a value, a timestamp and a location.


### Entities

#### Data Point

A point in world space that contains data and a visualization.

#### Visualization

A visualization of data in world space. Each Data Point can have only one visualization at a time.

#### Visualization Object (Vis Object)

A single entity in a visualization. Usually used to display multiple copies of the visualization during History view.


### User Interface

#### Information Card (Info Card)

The slide-able card at the bottom of the screen.

#### Minimap

The small map in the right corner of the app, that is visible when having the information card collapsed.

#### History View

The sliders on the left of the screen after activating the history with the 'Clock' button on the right.


## Folder Structure

<img src="https://github.com/user-attachments/assets/68d1bd60-b16c-4d2f-9278-a400d5d2eef0" height="360">

In the main Assets folder of the project there is a sub-folder called Dataskop which includes everything that was created during the research project.

Folders outside the Dataskop folder contain third party packages, resources and SDKs that are used by the project, for example Mapbox and Unity packages.

## World Scene Structure

<img src="https://github.com/user-attachments/assets/d05afbb5-ecc3-484c-87a4-08db97471aff" height="360">

The scene titled "World" is the main scene of the application and has GameObjects already in the scene.

### Directional Light

The default Unity light.


### AR Session / AR Session Origin

The Augmented Reality specific GameObjects that make the app be able to process AR features. It also contains the AR Camera which also handles movement and and raycasts in the 3D scene.


### AdditionalCameras

Contains cameras used for the minimap and overview map displayed in the user interface.


### LocationProviderFactory

Handles real world location based functions using the devices GPS. Also used to spoof GPS data to be able to use it in the editor without deploying to a phone.


### Map

A Mapbox specific object that handles the display and rasterization of real world map. Also handles conversion between Latitude / Longitued / Altitude and x/y/z in Unity space. More info on that can be found in the [Mapbox Documentation](https://docs.mapbox.com/unity/maps/guides/)


### UserMapIcon / DevicesNearbyRadius

Map / Minimap specific objects that get displayed only on those. The user icon and a radius display, which highlights devices only in the radius around the user.


### Calibrator

The calibrations process relies heavily on the device telemetry.

This GameObject handles the calibration process that a user has to go through after each start of the application. It contains steps to find North (North Alignment of the World), the ground to place elements on a fixed offset from the ground and a room scan to make the Augmented Reality more stable and less prone to drifting.


### DataManager

Handles fetching and persisting data from the Dataskop Backend.


### DataPointsManager

Handles spawning, modifying and deleting DataPoints in the world.


### DataPointsContainer

Spawned DataPoints will be put as childs in this container.


### DataAttributeManager

Keeps track and handles changes of attributes the user selects.


### VisualizationRepo

Contains all available Visualization prefabs.


### SettingsManager

Manages Player Preferences that can persist through application exits.


### UserInterface

UI-Toolkit based interface. Contains all elements the user has access to in the interface.

This includes:

* Notifications
* Settings
* Information Card
* Calibration
* Visualization & Attribute Selector
* Minimap
* History Slider

The User Interface also handles the distinction between UI and World touches.

## Prefabs / Scriptable Objects

The project makes use of Prefabs to spawn and change values of pre-configured templates.

<img src="https://github.com/user-attachments/assets/bdfdd7c7-23bd-4cf5-b0c3-cecc50702b23" height="360">

### DataPoint

The DataPoint is the base object of a device spawned at a point (Latitude/Longitude) in world space. It keeps track of the world position and holds its sensor data and visualization.

### Visualizations

Visualization Prefabs contain information on how a visualization looks and what it does with the data it receives from the data point. There are currently three basic visualizations implemented and one multivariate visualization which can combine multiple sensors from one device.

To implement new visualizations that has your own functionality and want to make use of the current features, refer to the ['How do I create a new visualization?'](https://github.com/Dataskop/dataskop-ar/wiki/Guides#how-do-i-create-a-new-visualization) guide.

#### Bar

A fully 3D visualization with a fillable bar. Displays its Value, Min/Max Values of the measurement definition, Name and Date of the measurement. With History View enabled the visualization object gets rotated.

<img src="https://github.com/user-attachments/assets/2ba4dcfc-c76b-4c47-9bc4-be59fb58252b" height="360">

<img src="https://github.com/user-attachments/assets/d1b14418-1f85-4e88-af94-f56be09e41f8" height="256">


#### Dot

A 2D Sprite displayed in the world with the value on it. It displays the Name, Value and the Date of the measurement.

<img src="https://github.com/user-attachments/assets/71d666e1-f1ef-49bb-ab3a-a6a693d62780" height="256">


#### Bubble

A 2D Sprite similar to the Dot Visualization, but the area of the sprite is determined by the value that lies between the min and maximum value. It displays the Name, Value and the Date of the measurement.

<img src="https://github.com/user-attachments/assets/c78d4d2b-c382-41cf-9a36-4c93e3ee6f61" height="256">


#### Radial Bar

A 2D sprite that includes all available attributes with their latest measurement and displays it in a radial bar around the center. It is possible to switch through the attributes by swiping left or right and see information about each value on the display. It displays the current color-coded attribute, its name, min/max range, the latest value and its date. It also has indicators for left and right swipe interactions.

<img src="https://github.com/user-attachments/assets/e8dbfaf7-7f9c-411b-8af7-7af82e6b78a0" height="256">

The visualization also supports min/max values that go into negative values.


