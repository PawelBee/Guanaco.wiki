Group of components that define the boundary conditions for the model.

### Support ###
Creation of supports based on the input geometry: the support is created at every node lying within distance tolerance defined at SetBCs step.

	Geometry		–	points/curves/breps that define the support
	SupportType		–	support type, choose from a custom component SupportType
	Name			–	unique name of the group of supports

![Support](https://github.com/PawelBee/Guanaco/blob/master/Wiki/Images/BoundaryConditions/Support.png)

### SupportType ###
A checkbox component, each box represents a degree of freedom to be blocked. The last button blocks translation of all relevant nodes as well as the nodes of the adjoining elements. This is a dirty solution of a CalculiX problem with blocking rotation around the normal of an element.

![SupportType](https://github.com/PawelBee/Guanaco/blob/master/Wiki/Images/BoundaryConditions/SupportType.png)

### GravityLoad ###
Creation of a gravity load.

	Value			–	gravity factor as a vector

![GravityLoad](https://github.com/PawelBee/Guanaco/blob/master/Wiki/Images/BoundaryConditions/GravityLoad.png)

### NodalForce ###
Creation of a point load. The load is being created in the nearest node laying within the distance tolerance defined at BuildModel step. If no nodes lay close enough, the load is not created.

	Point			–	point where the load is meant to be created
	Force			–	force values as a vector

![NodalForce](https://github.com/PawelBee/Guanaco/blob/master/Wiki/Images/BoundaryConditions/NodalForce.png)

### NodalMoment ###
Creation of a nodal moment. The load is being created in the nearest node lying within the distance tolerance defined at BuildModel step. If no nodes lay close enough, the load is not created.

	Point			–	point where the load is meant to be created
	Axis			–	axis of the moment
	Moment			–	moment value as a scalar

![NodalMoment](https://github.com/PawelBee/Guanaco/blob/master/Wiki/Images/BoundaryConditions/NodalMoment.png)

### PressureLoad ###
Creation of a pressure load along the normal of each finite element in a given area. The load is being applied to all elements, which nodes lie within the distance tolerance defined at BuildModel step. If no elements lay close enough, the load is not created.

	Surfaces		–	surfaces to which the load is being applied
	Value			–	pressure value

![PressureLoad](https://github.com/PawelBee/Guanaco/blob/master/Wiki/Images/BoundaryConditions/PressureLoad.png)

### InfillLoad ###
Creation of a pressure load defined with a function (e.g. hydrostatic load). The load function can have 3 parameters: infill density (variable g), distance from the centerpoint of an element to the top of the infill (variable x) and total height of the infill volume (variable z). The load is being applied to all elements, which nodes lay within the distance tolerance defined at BuildModel step. If no elements lie close enough, the load is not created.

	Volumes			–	volumes of the infill, must be closed breps
	LoadFunction		–	load function as defined above
	InfillDensity		–	density of an infill in units

![InfillLoad](https://github.com/PawelBee/Guanaco/blob/master/Wiki/Images/BoundaryConditions/InfillLoad.png)

### SetBCs ###
A step where the boundary conditions are applied to the previously created and meshed model.

	Model			–	model to which the boundary conditions are applied
	Loads			–	loads to be applied
	Supports		–	supports to be applied

![SetBCs](https://github.com/PawelBee/Guanaco/blob/master/Wiki/Images/BoundaryConditions/SetBCs.png)