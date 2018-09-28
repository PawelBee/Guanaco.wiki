Group of components to build, preview and run the model.

| First Header  | Second Header |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |

### BuildModel ###
Build a model based on the building components.  
| Command | Description |
| --- | --- |
| git status | List all new or modified files |
| git diff | Show file differences that haven't been staged |

| Name | name of the model | 
Directory	–	directory to store the model, temp directory used if empty
Components	–	components of which the model consists
Tolerance	–	distance tolerance for definition of mesh and boundary conditions



### ModelPreview ###
Preview the model.
Model	–	model to be previewed
Nodes	–	preview nodes
Thickness	–	preview thickness of the elements
Edges	–	preview edges
LCS	–	preview local coordinate systems of the elements
Loads	–	preview loads
Supports	–	preview supports
ComponentNumbers	–	preview component numbers
NodeNumbers	–	preview node numbers
ElementNumbers	–	preview element numbers
LoadValues	–	preview load values
TextFactor	–	size factor for tags
GraphicFactor	–	size factor for vectors and supports
BarIds	–	IDs of the bars to be previewed, default all
PanelIds	–	IDs of the panels to be previewed, default all


### CCXSolveModel ###
Solve the model with the use of CalculiX.
Run	–	calculations start then true
Model	–	model to be solved
Nonlinear	–	run nonlinear analysis if true
Threads	–	maximum number of threads to be used by CalculiX
