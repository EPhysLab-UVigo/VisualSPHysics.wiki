## Floating box

In this case we are going to simulate a floating box moved by the action of the waves produced by a piston. This case is included in the [official package of DualSPHysics ](http://dual.sphysics.org/index.php/downloads/). You can find extra documentation about this case in the official guide or the [WIKI](https://github.com/DualSPHysics/DualSPHysics/wiki/12.-Testcases#1211-floating).

1. So, once we have unzipped the DualSPHysics package, go to the `DualSPHysics_v4.2\examples\main\11_Floating` folder.
2. Open the `CaseFloating_Def.xml` with a text editor. Then modify the line `<definition dp="0.1" units_comment="metres (m)">` and set the parameter `dp` to `0.25`. In this way we will reduce the number of particles, so the simulation will run faster and it will be easier to learn.
3. We will also modify the writing time step. We will make an animation with 24fps, so we will modify the line `<parameter key="TimeOut" value="0.1" comment="Time out data" units_comment="seconds" />` and change the `value` parameter to `0.04`.
4. Now we can run the simulation. If you have a Nvidia GPU run the script `wCaseFloating_win64_GPU.bat` if not `wCaseFloating_win64_CPU.bat`. There are also scripts for GNU/Linux! (`xCaseFloating_linux64_GPU.sh` and `xCaseFloating_linux64_CPU.sh`).
