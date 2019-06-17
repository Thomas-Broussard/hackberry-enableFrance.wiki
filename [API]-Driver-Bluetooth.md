
# class `Hackberry_bluetooth` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`Hackberry_bluetooth`](#class_hackberry__bluetooth_1a5edb2441375d6fe6df49a9fb96754552)`()` | Constructor of the Bluetooth module driver
`public void `[`init`](#class_hackberry__bluetooth_1ac6208a2910dee90dd777f09c762e23c2)`(unsigned char pinRx,unsigned char pinTx,unsigned char pinPower)` | Initialize the Bluetooth module driver
`public void `[`start`](#class_hackberry__bluetooth_1a9e0924c25d55cecff96acd5bec10f747)`()` | start Bluetooth module
`public void `[`stop`](#class_hackberry__bluetooth_1a03899bd5ae37d1216af02900e0a032f3)`()` | stop Bluetooth module
`public bool `[`isStarted`](#class_hackberry__bluetooth_1ac4aed32a72aa39816361dd75b57ed1ae)`()` | check if bluetooth module is started or not
`public unsigned long `[`getLastActivityTime`](#class_hackberry__bluetooth_1a15507939b30f8328a77bb4a08eb7a20c)`()` | Get the last activity time of the bluetooth module Remark : the activity time is updated when bluetooth module is started, when it send something, or when it receive something. This function is mainly use to do an automatic shutdown of the module when it is unused (since 10 minutes for example)
`public void `[`send`](#class_hackberry__bluetooth_1a7c3f8e35a12fcc60c56093965c94718b)`(char c)` | send character through bluetooth emitter
`public void `[`send`](#class_hackberry__bluetooth_1a863563f177b407300a33c661d47c4205)`(String message)` | send String through bluetooth emitter
`public void `[`send`](#class_hackberry__bluetooth_1a88b6e1c40609864dd727b8bb21481c6a)`(int message)` | send Integer through bluetooth emitter
`public String `[`receive`](#class_hackberry__bluetooth_1acc18d50992eb1a5efd745227f16ee21d)`()` | check if data are available in buffer of bluetooth receiver
`public void `[`setName`](#class_hackberry__bluetooth_1affd2fb95f30112c52c9835e9ce0fdf0a)`(String name)` | Set the bluetooth module name
`public bool `[`setPassword`](#class_hackberry__bluetooth_1a45d95f0ee96d1306db831afb54fe4c00)`(String password)` | Set the password of the bluetooth module
`public void `[`setBaud`](#class_hackberry__bluetooth_1a2f83d15b06dc13fe4ad6e6dde1049611)`(unsigned long baudrate)` | Set the bluetooth speed communication

## Members

#### `public  `[`Hackberry_bluetooth`](#class_hackberry__bluetooth_1a5edb2441375d6fe6df49a9fb96754552)`()` 

Constructor of the Bluetooth module driver

#### `public void `[`init`](#class_hackberry__bluetooth_1ac6208a2910dee90dd777f09c762e23c2)`(unsigned char pinRx,unsigned char pinTx,unsigned char pinPower)` 

Initialize the Bluetooth module driver

#### Parameters
* `pinRX` digital input - hackberry RX pin (= bluetooth TX pin) 

* `pinRX` digital output - hackberry TX pin (= bluetooth RX pin) 

* `pinPower` digital output - used to power ON/OFF the bluetooth module

#### `public void `[`start`](#class_hackberry__bluetooth_1a9e0924c25d55cecff96acd5bec10f747)`()` 

start Bluetooth module

#### `public void `[`stop`](#class_hackberry__bluetooth_1a03899bd5ae37d1216af02900e0a032f3)`()` 

stop Bluetooth module

#### `public bool `[`isStarted`](#class_hackberry__bluetooth_1ac4aed32a72aa39816361dd75b57ed1ae)`()` 

check if bluetooth module is started or not

#### Returns
true if started. false otherwise

#### `public unsigned long `[`getLastActivityTime`](#class_hackberry__bluetooth_1a15507939b30f8328a77bb4a08eb7a20c)`()` 

Get the last activity time of the bluetooth module Remark : the activity time is updated when bluetooth module is started, when it send something, or when it receive something. This function is mainly use to do an automatic shutdown of the module when it is unused (since 10 minutes for example)

#### Returns
last activity time (in ms)

#### `public void `[`send`](#class_hackberry__bluetooth_1a7c3f8e35a12fcc60c56093965c94718b)`(char c)` 

send character through bluetooth emitter

#### Parameters
* `c` character to send

#### `public void `[`send`](#class_hackberry__bluetooth_1a863563f177b407300a33c661d47c4205)`(String message)` 

send String through bluetooth emitter

#### Parameters
* `message` String to send

#### `public void `[`send`](#class_hackberry__bluetooth_1a88b6e1c40609864dd727b8bb21481c6a)`(int message)` 

send Integer through bluetooth emitter

#### Parameters
* `message` Integer to send

#### `public String `[`receive`](#class_hackberry__bluetooth_1acc18d50992eb1a5efd745227f16ee21d)`()` 

check if data are available in buffer of bluetooth receiver

#### Returns
data received as String

#### `public void `[`setName`](#class_hackberry__bluetooth_1affd2fb95f30112c52c9835e9ce0fdf0a)`(String name)` 

Set the bluetooth module name

#### Parameters
* `name` Name to apply

#### `public bool `[`setPassword`](#class_hackberry__bluetooth_1a45d95f0ee96d1306db831afb54fe4c00)`(String password)` 

Set the password of the bluetooth module

#### Parameters
* `password` to apply 

#### Returns
true if password is correctly set, false otherwise

#### `public void `[`setBaud`](#class_hackberry__bluetooth_1a2f83d15b06dc13fe4ad6e6dde1049611)`(unsigned long baudrate)` 

Set the bluetooth speed communication

#### Parameters
* `baudrate` speed to apply (in baud per seconds)
