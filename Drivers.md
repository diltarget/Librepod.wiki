The driver system is how hardware and software process are managed by librepod. They can either be implemented as XML or JavaScript inside the driver folder.
# XML
The driver system allows for implementing a driver in xml where you bring your own executable. This is in order to maintain compatibility with existing systems where you have a working executable for your hardware. Librepod loads the xml at start up loading them into memory for use.
## Implementation
Lets say we need to add temperature/humidity modules so we need a way to call temperature and humidity of the individual devices

    <temp>
    <gettemp id="var">./temperature {id}</gettemp>
    <gethum id="var">./humidity {id}</gethum>
    <getConfigTemp id="config">./temperature {id}</getConfigTemp>
    <getAllTemp id="all">./temperature {id}</getAllTemp>
    </temp>

Now when you make a call of the temperature driver you can call gettemp and place an id that specifies the identity of the specific module. 
### Data Types
"var" The var datatype is a literal where the contents of the value are interpreted as a string passed into the bash command.

"config" The config datatype reads from the drivers config file values. This is a bit more secure since you can set a specific list of allowed strings that can be passed. You can create a config file for your driver in the drivers/config folder by making a .json storage for each id.

"all" The all datatype turns the call into an iterable call where all values in the config file are passed.

# JavaScript
While JavaScript currently does not have the conveniences of datatype management and it requires a little more technical development it can improve performance of the driver and be more dynamic.
## Implementation
To make a JavaScript driver you need to be familiar with JavaScript modules. Lets develop a simple system to read and store data into memory.

     var data = {};
     module.exports={
	     set: function(i,callback)
	     {
		     if(i.tag == undefined || i.val == undefined) return;
		     data[i.tag]=i.val;
		     callback(i.val+" logged to "+i.tag);
	     },
	     get: function(i,callback)
	     {

		     if(i.tag == undefined) return;
		     callback(data[i.tag]);
			
	     }
     };

The code you want to export to be a callable function is added in side the module.exports with two parameters. The first parameter is an object of the parameters being passed. The second is a callback function where the result of the function is passed.