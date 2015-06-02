When you run `test/polar2.js` on RaspberryPi and sending data over serial port to windows PC, you can use this code to read data on Windows PC.
```js
var com = require('serialport');
 
var serialPort = new com.SerialPort('COM11',{
  baudrate:115200,
  parser: com.parsers.readline('\r\n')
});
 
serialPort.on('open',function() {
  console.log('Port open');
});
 
serialPort.on('data', function(data) {
  console.log(data.toString());
});
```