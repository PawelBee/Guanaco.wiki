Group of components responsible for meshing of the geometry and manipulating the resultant mesh.

### GmshParams ###
A component where the meshing parameters for Gmsh are created and stored.

	ElementShape		–	shape of the element (default tri), to be chosen using a predefined drop-down component Element2DShape
	MeshAlgorithm		–	meshing algorithm, to be chosen using a predefined drop-down component MeshAlgorithm
	MaxCharLength		–	maximum characteristic length of the edge of a single element
	SecondOrder		–	second order elements are created if true
	SmoothingSteps		–	number of smoothing steps to be performed
	HighOrderOptimization	–	high order optimization to be performed if true
	OptimizationThreshold	–	threshold value for high order optimization
	UnifyFaces		–	an attempt to unify face normals is made if true

![GmshParams](https://github.com/PawelBee/Guanaco/blob/master/Wiki/Images/Mesh/GmshParams.png)

### GmshModel ###
Meshing the input model. The output is a Guanaco mesh, not Grasshopper mesh (can be converted to it with ToGHMesh component). Further information about meshing is available in Gmsh manual.

	Run			–	process runs if true
	Model			–	model to be meshed
	GmshParams		–	meshing parameters for Gmsh
	ReducedIntegration	–	reduced integration scheme is used by CalculiX if true

![GmshModel](https://github.com/PawelBee/Guanaco/blob/master/Wiki/Images/Mesh/GmshModel.png)

### GmshMeshAlgo ###
A dropdown to choose the meshing algorithm. 
 
![GmshMeshAlgo](https://github.com/PawelBee/Guanaco/blob/master/Wiki/Images/Mesh/GmshMeshAlgo.png)

### Element2DShape ###
A dropdown to choose the preferred shape of an element (tri/quad). 

![Element2DShape](https://github.com/PawelBee/Guanaco/blob/master/Wiki/Images/Mesh/Element2DShape.png)

### ToGHMesh ###
Convert the Guanaco mesh to Grasshopper mesh & curve format. Note that this leads to losing 2nd order elements as well as all other information that does not define the topology of the elements.

	GCOMesh			–	Guanaco mesh to be converted to Grasshopper type

![ToGHMesh](https://github.com/PawelBee/Guanaco/blob/master/Wiki/Images/Mesh/ToGHMesh.png)
