LibrePod scripting is done with XML following the logical flow of EVENT > CALL. The events specified in the events folder are invoked when the script refers to it and the contents are executed when the event does the callback.

##Implementation
Lets say we have an event called getTemp that takes a parameter called interval that is how often you want the temperature to be retrieved and a data storage driver called data. You can construct a script like this.

<getTemp interval="10000">
<data>
<set tag="temp" val="{temp}"/>
</data>
</getTemp>

### Syntax

     <EVENT>
     <DRIVER>
     <CALL/>
     </DRIVER>
     </EVENT>

Every script file needs to be contained around one event. Inside every event you have your drivers taf with the driver's call tag inside

     <set tag="temp" val="{temp}"/>

The use of {} is an escape operator for certain types of data that have been passed. Using "temp" is a string literal syntax where "temp" is literally pass, while "{temp}" refers to the temp value returned by the event getTemp.