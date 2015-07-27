An Event, a special component in a library, is a JavaScript module that is used to execute a series of commands at a certain action. In an earlier implementation of librePod, information such as temperature was retrieved by asking the hardware for the temperature when you need the data. This system allows for the data to be retrieved by an event and passed to a server side script.

## Implementation
Lets create an event that updates temperature every specified interval and returns the data as temp. 

     module.exports={
	     event: function(o,callback){
		     if(typeof callback != "function" || o == undefined) return;
                     if(o.interval == undefined) return;
		     
		     setInterval(function(){getTemp(callback)},parseInt(o.interval));

	     }
     };

     function getTemp(callback){
          var temp;
          /*FILL temp with correct data*/
          callback(temp);
     }

You need to follow the standard module.exports syntax for a JavaScript module; however, the function that is called for an event must be titled event to be detected by the program. The event takes two parameters. The first is an object with the parameters passed to the event. The second is a callback that takes an object of return values.