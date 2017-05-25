The MPI Implementations library makes it possible to easily split a system up into a grid. So if I were dealing with a simulation that was defined by x=100, y=100 and z=100, I might want to split this system up between 4 processors. so that:

Processor 0 
x={0,50},y={0,50},z={0,100}

Processor 1 
x={50,100},y={0,50},z={0,100}

Processor 2 
x={0,50},y={50,100},z={0,100}

Processor 3 
x={50,100},y={50,100},z={0,100}

Therefore each processor is responsible for what happens within it's own subsystem. Basically this library contains tools to map the processors to the system. It at the moment is limited to mapping the dimensions to the processors such that each processor receives uniform dimensions to the other processors. 