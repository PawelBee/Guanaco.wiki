Group of components to manipulate the material data.

### MaterialIsotropic ###
Create an isotropic material based on its mechanical properties.

	Name			–	unique name of the material
	E			–	Young’s modulus of the material
	v			–	Poisson ratio of the material
	Density			–	density of the created material

![MaterialIsotropic](https://github.com/PawelBee/Guanaco/blob/master/Wiki/Images/Material/MaterialIsotropic.png)

### MaterialEngineeringConstants ###
Create an orthotropic material based on its mechanical properties.

	Name			–	unique name of the material
	E1			–	Young’s modulus of the material in x direction
	E2			–	Young’s modulus of the material in y direction
	E3			–	Young’s modulus of the material in z direction
	v12			–	Poisson ratio of the material in xy
	v13			–	Poisson ratio of the material in xz
	v23			–	Poisson ratio of the material in yz
	G12			–	shear modulus of the material in xy
	G13			–	shear modulus of the material in xz
	G23			–	shear modulus of the material in yz
	Density			–	density of the created material

![MaterialEngineeringConstants](https://github.com/PawelBee/Guanaco/blob/master/Wiki/Images/Material/MaterialEngineeringConstants.png)