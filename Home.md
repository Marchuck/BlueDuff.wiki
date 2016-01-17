Welcome to the BlueDuff wiki! 

How to use this library?
#Setup
Put into your manifest 

    <uses-permission android:name="android.permission.BLUETOOTH" />
    <uses-permission android:name="android.permission.BLUETOOTH_ADMIN" />


# create instance
`BlueDuff blueDuff = new BlueDuff();
//or specify capacity of buffer(for transfer data) and delay
BlueDuff blueDuff = new BlueDuff(1024,50); //means every frame of data will be received with 50 ms delay.`

If you are connecting to uC, delay less than 10 ms may produce splitting received frames (for example: uC sent 16 bytes, and you will receive 1 byte and next 15 bytes separately). Increase this value respectively.

#get bonded devices

just call static rx-based method:

`BlueDuff.getBondedDevices().subscribe(...) //returns list of devices(not Set!)`

#Connect to selected device
`blueDuff.connectToDevice(device, new BlueInterfaces.OnConnectedCallback() {

            @Override
            public void onConnected() {
                  //switch view / send first bunch of data
                  //you may need to use runOnUiThread(...)
            }
        }, new BlueInterfaces.DataReceivedCallback() {
            @Override
            public void onDataReceived(byte[] bytes) {
                //do something with received data
            }
        });`
#obtain a BluetoothSocket
`blueDuff.initComm(device, flag).subscribe(...);`

Flag indicates if connection should be secure (true) or insecure (false)
#send data

After obtaining connection we can send data to device
Call this on the same reference as you called connectToDevice() / connectToFirstDevice()

`blueDuff.writeData("HELLO WORLD".getBytes());`

