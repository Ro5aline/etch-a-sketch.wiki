**Cornell University**

**CS 5424: Interactive Device**

**Lab6: Etch a Sketch**

**Jieneng Yang**

**Wanlin Li**

**04/04/2018**

# Part A. Node Canvas
## Where in this code does the drawing occur?
From Client.js:

`socket.on('new-pos', function(newPosition) { // handling new sensor values`

      `//TODO: Map the incoming 10-bit numbers to the height and width of the screen.`
      `// See https://github.com/soulwire/sketch.js/wiki/API for sketch references`

      `if(firstMessage){ // if its the first message store that value as previous`
        `firstMessage=false;`
        `previousPosition=newPosition;`
      `}else{ // any other message we use to draw.`
        `ctx.lineCap = 'round';`
        `ctx.lineJoin = 'round';`
        `ctx.fillStyle = ctx.strokeStyle = COLOUR;`
        `ctx.lineWidth = radius;`
        `ctx.beginPath();  //begin a adrawing`
        `ctx.moveTo( previousPosition[0], previousPosition[1] ); // from`
        `ctx.lineTo( newPosition[0],  newPosition[1]); // to`
        `ctx.stroke(); // and only draw a stroke`
        `previousPosition=newPosition; // update to the new position.`
       `}`
    `});`
## What are the inputs to the drawing function?

In the sensorCode.ino, it should be a position array to define X and Y values for defining the position of a point to draw on.

## How can the screen be cleared?
From client.js

`socket.on('reset', function() { // on a 'reset' message clean and reste firstMessage`
`firstMessage=true;`
`ctx.clear();`
`And from Server.js`
`if(data=='rst'){  // if its the 'rst' string call reset`
    `io.emit('reset');`

# Part B. Etch a Sketch

## Describe which sensors you are using as inputs and why.

I used the potentiometer and an accelerometer because these 2 sensors make more sense for users to be in control, and more fun. But I used a different one and I decided to do old-fashioned 2 Potentiometer. (considering as an application of wearable device)

## In what format does the server expect the X & Y values from the Arduino?

I think it is going to be XY coordinates from Arduino 

## What else does the Arduino need to do? The sensorCode folder has an almost working example.

The Arduino needs to read sensor outputs and store in a string, then transmit the values to the serial port.
## What range of output X & Y values does you need? Is it better to map the values from the inputs to the outputs in the Arduino code, the Node code or Client code? Why?

The range of X&Y is limited to the size of the canvas screen.In client.js, the limitation is set up to map the canvas, and the actual value limit goes up to 1024.

We think it is better to map the outputs in Arduino code, intuitively I think modifying Arduino code would reduce debugging friction and easier to prototype.

## How often do you need to be sending data from the Arduino?

The baud rate for the serial we choose 115200, the sampling frequency increase to achieve a better sample.
Include a copy of the Arduino code, and a copy of your Server and client-side code.

# Part C. Make it yours
* [Client Code](https://github.com/Ro5aline/etch-a-sketch/blob/master/public/client.js)
* [Server Code](https://github.com/Ro5aline/etch-a-sketch/blob/master/server.js)
* [Arduino Code](https://github.com/Ro5aline/etch-a-sketch/blob/master/sensorCode/sensorCode.ino)
![](https://github.com/Ro5aline/etch-a-sketch/blob/master/IMG_1813.JPG)
## [Lab6 Youtube](https://youtu.be/ki1FlJ_rtMk)