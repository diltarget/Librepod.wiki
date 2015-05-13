# XML
The driver system allows for implementing a driver in xml where you bring your own executable. This is inorder to maintain compatibility with existing systems where you have a working executable for your hardware. Librepod loads the xml at startup loading them into memory for use.
## Implementation
Lets say we need to add temperature/humidity modules so we need a way to call temperature and humidity of the individual devices

    <temp>
    <gettemp id="var">./temperature {id}</gettemp>
    <gethum id="var">./humidity {id}</gethum>
    </temp>

Now when you make a call of the temperature driver you can call gettemp and place an id that specifies the identity of the specific module. 
### Data Types
"var" The var datatype is a literal where the contents of the value are interpreted as a string passed into the bash command.

"config" The config datatype reads from the drivers config file values. This is a bit more secure since you can set a specific list of allowed strings that can be passed.

"all" The all datatype turns the call into an iterable call where all values in the config file are passed.

# Javascript
While javascript currently does not have the conviences of datatype management and it requires a little more technical development it can improve performance of the driver.
## Implementation
TODO