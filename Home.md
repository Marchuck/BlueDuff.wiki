Welcome to the BlueDuff wiki! 

How to use this library?

# create instance
`BlueDuff blueDuff = new BlueDuff();
//or specify capacity of buffer(for transfer data) and delay
BlueDuff blueDuff = new BlueDuff(1024,50); //means every frame of data will be received with 50 ms delay.`
If you are connecting to uC, delay less than 10 ms may produce splitting frames (for example: uC sent 16 bytes, and you will receive 1 byte and next 15 bytes separately)

#get bonded devices

just call static rx-based method:

`BlueDuff.getBondedDevices().subscribe(...) //returns list of devices(not Set!)`

#Connect to selected device
blueDuff.connectToDevice(device, onConnected, onDataReceived);

#obtain a BluetoothSocket
blueDuff.initComm(device, isConnectionShouldBeSecure).subscribe(...);

#send data

After obtaining connection we can send data to device
Call this on the same reference as you called connectToDevice() / connectToFirstDevice()

blueDuff.writeData("HELLO WORLD".getBytes());