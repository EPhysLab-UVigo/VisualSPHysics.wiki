VisualSPHysics is integrated into Blender user interface. So objects imported from DualSPHysics simulations behave like regular Blender objects.

## Importing DualSPHysics Objects

To add a DualSPHysics object to your scene, you simply need to open the add object menu with **SHIFT A** and then go to **Mesh → DualSPHysics Object**. A file dialog will be open. Here you can navigate to the folder where the VTK files are located. If you open a file that belongs to a sequence (e.g. Surface_0150.vtk), VisualSPHysics will detect first and last steps, and load automatically the file corresponding to the current time step.

Check the object properties before accepting. These properties are located in the bottom left of the dialog:

* **Object Type**: here we have four options:
  * **Fluid Object**: for fluid isosurface objects.
  * **Rope Object**: for objects like ropes or moorings.
  * **Foam Object**: for foam simulations.
  * **Other Object**: for floating bodies or boundaries.
* **Smooth Shading**: enable or disable the smooth shading.
* **Validate Mesh**: enable it if you detect artifacts on the fluid surface.
* **Transfer UV Maps**: enable it if you use textures for the floating objects.
* **Motion Blur**: enables the generation of the necessary data to enable _Motion Blur_ effect for objects of the simulation.

You can change the properties of the object by selecting the object, pressing n key to show the properties panel and scrolling down to DualSPHysics Object Properties.

## Foam simulation

In order to run foam simulations, you will need a DualSPHysics simulation and its particle output data. For this, you should use the [PartVTK tool](https://github.com/DualSPHysics/DualSPHysics/wiki/Postprocessing#visualization-of-particle-output-data).

The foam simulation can be run from command line or directly from Blender.

### Foam simulation parameters

The parameters of the simulation are detailed below:

* **File Paths Section**: In this section are found the different parameters that define the input and output files.
  * **Input Path**: the directory where the input vtk files are located.
  * **Input Prefix**: prefix of the input files. For example, if we have files like "PartFluid_0001.vtk", the prefix would be "PartFluid".
  * **Output Path**: the directory where the output files will be placed.
  * **Output Prefix**: prefix of the output files.
  * **XML**: the XML file of the DualSPHysics simulation.
* **Time Range Section**: specifies the first and last time steps of the simulation. This should be the same or a subset of the DualSPHysics fluid simulation.
  * **Starting step**
  * **Ending step**
* **Configurable Thresholds Section**: the foam is produced basically due to trapped air in turbulent zones and also in wave crests. The more kinetic energy is in the fluid particles, the more foam particles will be generated. There are several thresholds to adjust how much foam is generated in each case. The default values produce acceptable results in most cases but can be adjusted for better results. For more information about how these parameters alter the simulation, you can read the conference paper [Advanced fluid visualisation with DualSPHysics and Blender
](https://www.researchgate.net/publication/321420314_Advanced_fluid_visualisation_with_DualSPHysics_and_Blender).
  * **Min Trapped Air Threshold**
  * **Max Trapped Air Threshold**
  * **Min Wave Crests Threshold**
  * **Max Wave Crests Threshold**
  * **Min Kinetic Energy Threshold**
  * **Max Kinetic Energy Threshold**
* **Diffuse Material Volume Section**: this refers to the amount of foam that will be generated. By using the default thresholds, it is possible to achieve acceptable results by modifying just this two parameters.
  * **Diffuse Trapped Air Multiplier**
  * **Diffuse Wave Crests Multiplier**
* **Particle Category Section**: these parameters adjust which particles are considered spray, foam or bubbles. The foam particles are classified depending on the amount of surrounding fluid particles.
  * **Spray Density**
  * **Bubbles Density**
* **Foam Lifetime Section**: foam particles (not bubbles nor spray) have a lifetime. This can be controlled with the following parameter.
  * **Life Time Multiplier**
* **Bubbles Advection**: these parameters control the bubble movement.
  * **Buoyancy Control**: adjusts how much the bubbles float.
  * **Drag Control**: adjusts how much the bubbles are dragged by the fluid.
* **Section Domain Limits**:
  * **Enable Custom Domain Limits**: if disabled, the domain limits are read from the XML of the DualSPHysics simulation. If enabled these limits can be customized, fluid particles out of the domain will be discarded for the foam simulation. Foam particles out of the domain will be removed.
  * **DomainMinx**
  * **DomainMiny**
  * **DomainMinz**
  * **DomainMaxx**
  * **DomainMaxy**
  * **DomainMaxz**