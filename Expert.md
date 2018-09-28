Group of components allowing manual manipulation of the input files prior to running them. To do it, first build the file, change it, save and then run. For expert users only.

### CCXBuildFile ###
Build an input file for CalculiX.

	Run			–	the input file is built when true
	Model			–	model for which the file is to be built
	Nonlinear		–	nonlinear analysis input file is built if true

![CCXBuildFile](https://github.com/PawelBee/Guanaco/blob/master/Wiki/Images/Expert/CCXBuildFile.png)

### CCXRunFromFile ###
Run the model from a file.

	Run			–	the analysis is run when true
	Model			–	model for which the file is to be run without automatic build
	Threads			–	max. number of threads to be used by CalculiX

![CCXRunFromFile](https://github.com/PawelBee/Guanaco/blob/master/Wiki/Images/Expert/CCXRunFromFile.png)

### GmshBuildFile ###
Build input files for Gmsh.

	Run			–	the input file is built when true
	Model			–	model for which the file is to be built
	GmshParams		–	meshing parameters to be used by Gmsh

![GmshBuildFile](https://github.com/PawelBee/Guanaco/blob/master/Wiki/Images/Expert/GmshBuildFile.png)

### GmshRunFromFile ###
Run the model from a file.

	Run			–	meshing is run when true
	Model			–	model for which the file is to be run without automatic build
	ReducedIntegration	–	reduced integration scheme is used by CalculiX if true
 
![GmshRunFromFile](https://github.com/PawelBee/Guanaco/blob/master/Wiki/Images/Expert/GmshRunFromFile.png)