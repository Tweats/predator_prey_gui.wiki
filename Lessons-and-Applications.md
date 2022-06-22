Lessons and Applications
The code developed in this project is relatively simple and should be easy to replicate and alter for a number of studies in the future.  In order to develop the project code a GUI integrated with MATLAB was developed to perform the project tasks.  The project tasks were to replicate the non-seasonal results and seasonal variability figures of the “Dynamics from a predator-prey-quarry-resource-scavenger model”. 
 
The first step in developing the code is to first define the functions M-file with “predatorprey” being the source for the differential equations.  It must be able to allow for the ODE to solve for several different values and initial conditions; the ODEs are defined as anonymous functions within the GUI function M-file.  This M-file will return the rates of the dependent variables as defined in the article, u(t), v(t), x(t), s(t) and y(t) are the population sizes of the seals (prey), polar bears (predator), lemmings (resource) and foxes (scavenger), respectively: 

𝑑𝑢/𝑑𝑡=𝜌𝑢(1−𝑢/𝑐)−𝜙(𝑢𝑣/𝑢+𝑔)

𝑑𝑣/𝑑𝑡=(𝜁𝜙𝑢/𝑢+𝑔)𝑣−𝛽𝑣

𝑑𝑠/𝑑𝑡=𝜇𝜙(𝑢𝑣/𝑢+𝑔)−𝛾𝑠−𝜓(𝑠𝑦/𝑥+𝑠+ℎ)

𝑑𝑥/𝑑𝑡=𝑟𝑥(1−𝑥/𝑘)−𝜃(𝑥𝑦/𝑥+𝑠+ℎ)

𝑑𝑦/𝑑𝑡=(𝜖𝜃𝑥+𝜂𝜓𝑠/𝑥+𝑠+ℎ)𝑦−𝛿𝑦

The constants c and k are the carrying capacities of the prey and the resource and ρ and r are their respective growth rates. The parameters φ and θ are the maximum rates at which the predators and scavengers consume their prey. The mortality rate of the predator is denoted by β and of the scavenger by δ. The parameters h and g are half-saturation constants and γ is the decay rate of the quarry. Finally, ζ , ε, η and μ are conversion factors, which we assume to be positive and smaller than unity. (Jansen and Van Gorder, 2017) 

The GUI is then developed into having the capabilities to allow the user to specify the time vector of the above rates for the solution.  A “RUN” button is also implemented to allow the solution to be found and produce necessary plots of the solutions.  This is the programmatic approach, it builds the main window of the user interface, adds all editable text boxes, adds non-editable text boxes, and the “RUN” button through internal functions of MATLAB.  

Another approach to the project task would to be building the above GUI-based program through ‘guide’. This method uses an interactive tool within the MATLAB software used to develop the GUI-based program required.  ‘Guide’ stands for GUI Development Environment and allows for the use of the program and the use of MATLAB internal functions. (Montas 2018)  This method includes defining the funcion, predatorprey, with all of its parameters, initial conditions, and equations.  The next step is to use ode45 to to solve the solution numerically, implement a for-loop to iterate values over the defined rate vectors and then plotted. This is relatively a more tedious code based on the number of functions and additional program usage, though it is improved because it does not separate the M-file as much as without GUI. 