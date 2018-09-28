Group of components to create building components.

### CreatePanel ###
Create a panel component.

	Surface			–	the geometry of a panel in a form of a Brep
	Thickness		–	thickness of a panel
	Material		–	panel material
	FEType			–	typology of a panel (shell/membrane/plane strain/plane stress)

![CreatePanel](https://github.com/PawelBee/Guanaco/blob/master/Wiki/Images/Components/CreatePanel.png)

### CreateBar ###
Create a bar component.

	Curve			–	the geometry of a bar in a form of a curve (currently only line is supported)
	Profile			–	profile of the bar
	Material		–	bar material
	Rotation		–	rotation around the axis of the bar
	XOffset			–	offset along the local X axis
	YOffset			–	offset along the local Y axis

![CreateBar](https://github.com/PawelBee/Guanaco/blob/master/Wiki/Images/Components/CreateBar.png)

### FE2DType ###
A dropdown to choose the typology of a panel (shell/membrane/plane strain/plane stress). 

![FE2DType](https://github.com/PawelBee/Guanaco/blob/master/Wiki/Images/Components/FE2DType.png)

### BoxProfile ###
Create a box profile.

	Name			–	unique name of the profile
	Height			–	height of the profile
	Width			–	width of the profile
	Thickness		–	thickness of the profile wall (a solid section if zero)

![BoxProfile](https://github.com/PawelBee/Guanaco/blob/master/Wiki/Images/Components/BoxProfile.png)

### TubeProfile ###
Create a tube profile.

	Name			–	unique name of the profile
	Diameter		–	diameter of the profile
	Thickness		–	thickness of the profile wall (a solid section if zero)

![TubeProfile](https://github.com/PawelBee/Guanaco/blob/master/Wiki/Images/Components/TubeProfile.png)
