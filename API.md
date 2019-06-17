# Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`BluetoothData`](#class_bluetooth_data) | 
`class `[`EEPROMUtils`](#class_e_e_p_r_o_m_utils) | 
`class `[`Hackberry`](#class_hackberry) | 
`class `[`Hackberry_battery`](#class_hackberry__battery) | 
`class `[`Hackberry_bluetooth`](#class_hackberry__bluetooth) | 
`class `[`Hackberry_buttons`](#class_hackberry__buttons) | TODO : A6 and A7 are analog inputs. Can't use DigitalRead function on them --> replace them by GPIO ?
`class `[`Hackberry_eeprom`](#class_hackberry__eeprom) | 
`class `[`Hackberry_hand`](#class_hackberry__hand) | 
`class `[`Hackberry_sensor`](#class_hackberry__sensor) | 
`class `[`Hackberry_servos`](#class_hackberry__servos) | 
`class `[`HC06`](#class_h_c06) | 
`class `[`HM11`](#class_h_m11) | 
`class `[`IBluetoothAT`](#class_i_bluetooth_a_t) | 
`class `[`IRSensor`](#class_i_r_sensor) | 
`class `[`ISensor`](#class_i_sensor) | 
`class `[`Routine_battery`](#class_routine__battery) | 
`class `[`Routine_bluetooth`](#class_routine__bluetooth) | 
`class `[`Routine_buttons`](#class_routine__buttons) | 
`class `[`Routine_calibration_sensor`](#class_routine__calibration__sensor) | 
`class `[`Routine_calibration_servos`](#class_routine__calibration__servos) | 
`class `[`Routine_eeprom_init`](#class_routine__eeprom__init) | 
`class `[`Routine_moves`](#class_routine__moves) | 
`class `[`RoutineHandler`](#class_routine_handler) | 
`class `[`VarSpeedServo`](#class_var_speed_servo) | 
`struct `[`Mapping_Struct`](#struct_mapping___struct) | Structure representing the EEPROM memory of the [Hackberry](#class_hackberry) board. The order of the variables is important here: it determines their place in the EEPROM memory.
`struct `[`servo_t`](#structservo__t) | 
`struct `[`ServoPin_t`](#struct_servo_pin__t) | 
`struct `[`servoSequencePoint`](#structservo_sequence_point) | 

# class `BluetoothData` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`BluetoothData`](#class_bluetooth_data_1a3f66325c2cc5efa8a019777330761706)`(SoftwareSerial * BTSerial)` | 
`public inline void `[`start`](#class_bluetooth_data_1a519362a4c555b2d6b8b9c490fc91c749)`()` | enable the bluetooth module
`public inline void `[`stop`](#class_bluetooth_data_1a73056815b228975a048f22d8eb0be9a2)`()` | disable the bluetooth module
`public inline bool `[`isEnabled`](#class_bluetooth_data_1aa8e56e638045f8bdde33abaea8965ff3)`()` | check if bluetooth module is enabled
`public inline void `[`send`](#class_bluetooth_data_1a43362319b2e29da1176eea34d7ca1561)`(char c)` | send character through bluetooth emitter
`public inline void `[`send`](#class_bluetooth_data_1afe865ea2b8f45cb67c9f2ee7d620be3f)`(String message)` | send String through bluetooth emitter
`public inline void `[`send`](#class_bluetooth_data_1a63b8699b5a7af58d34a1b80095f2f5ac)`(int message)` | send Integer through bluetooth emitter
`public inline String `[`receive`](#class_bluetooth_data_1a52086b8e38f23ba6906a6c386587ba0e)`()` | check if data are available in buffer of bluetooth receiver

## Members

#### `public inline  `[`BluetoothData`](#class_bluetooth_data_1a3f66325c2cc5efa8a019777330761706)`(SoftwareSerial * BTSerial)` 

#### `public inline void `[`start`](#class_bluetooth_data_1a519362a4c555b2d6b8b9c490fc91c749)`()` 

enable the bluetooth module

#### `public inline void `[`stop`](#class_bluetooth_data_1a73056815b228975a048f22d8eb0be9a2)`()` 

disable the bluetooth module

#### `public inline bool `[`isEnabled`](#class_bluetooth_data_1aa8e56e638045f8bdde33abaea8965ff3)`()` 

check if bluetooth module is enabled

#### Returns
true if enabled, false otherwise

#### `public inline void `[`send`](#class_bluetooth_data_1a43362319b2e29da1176eea34d7ca1561)`(char c)` 

send character through bluetooth emitter

#### Parameters
* `c` character to send

#### `public inline void `[`send`](#class_bluetooth_data_1afe865ea2b8f45cb67c9f2ee7d620be3f)`(String message)` 

send String through bluetooth emitter

#### Parameters
* `message` String to send

#### `public inline void `[`send`](#class_bluetooth_data_1a63b8699b5a7af58d34a1b80095f2f5ac)`(int message)` 

send Integer through bluetooth emitter

#### Parameters
* `message` Integer to send

#### `public inline String `[`receive`](#class_bluetooth_data_1a52086b8e38f23ba6906a6c386587ba0e)`()` 

check if data are available in buffer of bluetooth receiver

#### Returns
data received as String

# class `EEPROMUtils` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`EEPROMUtils`](#class_e_e_p_r_o_m_utils_1af6cb83df1a09bf6f0f210d819b0aa1dd)`()` | 
`public inline void `[`writeChar`](#class_e_e_p_r_o_m_utils_1afb1721e8841dc3d5d25e761493436a91)`(int addr,char data)` | 
`public inline void `[`writeInt`](#class_e_e_p_r_o_m_utils_1ac43b70d7a87a572391adcf138b806543)`(int addr,int data)` | 
`public inline void `[`writeStr`](#class_e_e_p_r_o_m_utils_1afb5f703964d05f1f85b4bde4be6da925)`(int addr,String data)` | 
`public inline void `[`writeFloat`](#class_e_e_p_r_o_m_utils_1a49558e831852053e76da5bcf4f9146d5)`(int addr,float data)` | 
`public inline char `[`readChar`](#class_e_e_p_r_o_m_utils_1aa05cb2282da641bcef151fb4db3ce65b)`(int addr)` | 
`public inline int `[`readInt`](#class_e_e_p_r_o_m_utils_1ab5521aa9dff3d39333b8e2300d980676)`(int addr)` | 
`public inline String `[`readStr`](#class_e_e_p_r_o_m_utils_1a9852d8cda14c9c2dcf76e78630df8a3c)`(int addr)` | 
`public inline float `[`readFloat`](#class_e_e_p_r_o_m_utils_1a82374cd70a911d35114a6b7d220eb917)`(int addr)` | 

## Members

#### `public inline  `[`EEPROMUtils`](#class_e_e_p_r_o_m_utils_1af6cb83df1a09bf6f0f210d819b0aa1dd)`()` 

#### `public inline void `[`writeChar`](#class_e_e_p_r_o_m_utils_1afb1721e8841dc3d5d25e761493436a91)`(int addr,char data)` 

#### `public inline void `[`writeInt`](#class_e_e_p_r_o_m_utils_1ac43b70d7a87a572391adcf138b806543)`(int addr,int data)` 

#### `public inline void `[`writeStr`](#class_e_e_p_r_o_m_utils_1afb5f703964d05f1f85b4bde4be6da925)`(int addr,String data)` 

#### `public inline void `[`writeFloat`](#class_e_e_p_r_o_m_utils_1a49558e831852053e76da5bcf4f9146d5)`(int addr,float data)` 

#### `public inline char `[`readChar`](#class_e_e_p_r_o_m_utils_1aa05cb2282da641bcef151fb4db3ce65b)`(int addr)` 

#### `public inline int `[`readInt`](#class_e_e_p_r_o_m_utils_1ab5521aa9dff3d39333b8e2300d980676)`(int addr)` 

#### `public inline String `[`readStr`](#class_e_e_p_r_o_m_utils_1a9852d8cda14c9c2dcf76e78630df8a3c)`(int addr)` 

#### `public inline float `[`readFloat`](#class_e_e_p_r_o_m_utils_1a82374cd70a911d35114a6b7d220eb917)`(int addr)` 

# class `Hackberry` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`Hackberry_hand`](#class_hackberry__hand)` `[`hand`](#class_hackberry_1a7d51e0552ec9fab783d237489fa3c8f3) | 
`public `[`RoutineHandler`](#class_routine_handler)` `[`routine`](#class_hackberry_1ad0aceeb63c5c4e041b53fc324df74e8a) | 
`public  `[`Hackberry`](#class_hackberry_1a703df0799daf653bbe9b8320ad626dc3)`()` | Constructor : map all the IOs to drivers
`public void `[`init`](#class_hackberry_1a8abccc93f62fc314c81c9aa9223987eb)`()` | Constructor : initialize the hand and all the drivers
`public void `[`init`](#class_hackberry_1a87a101b51c5b290391f008cf8a6bd5ac)`(bool selectedHand,int sensorType)` | Constructor : initialize the hand and all the drivers
`public void `[`setHand`](#class_hackberry_1ab9fca17070c7ccdd580a37ebc8bf4362)`(bool selectedHand)` | Set the hand type
`public void `[`setSensorType`](#class_hackberry_1a4fb59da11de874d11a4d02d6a58f2249)`(int sensorType)` | Set the sensor type

## Members

#### `public `[`Hackberry_hand`](#class_hackberry__hand)` `[`hand`](#class_hackberry_1a7d51e0552ec9fab783d237489fa3c8f3) 

#### `public `[`RoutineHandler`](#class_routine_handler)` `[`routine`](#class_hackberry_1ad0aceeb63c5c4e041b53fc324df74e8a) 

#### `public  `[`Hackberry`](#class_hackberry_1a703df0799daf653bbe9b8320ad626dc3)`()` 

Constructor : map all the IOs to drivers

#### `public void `[`init`](#class_hackberry_1a8abccc93f62fc314c81c9aa9223987eb)`()` 

Constructor : initialize the hand and all the drivers

#### `public void `[`init`](#class_hackberry_1a87a101b51c5b290391f008cf8a6bd5ac)`(bool selectedHand,int sensorType)` 

Constructor : initialize the hand and all the drivers

#### Parameters
* `selectedHand` hand type (RIGHT_HAND or LEFT_HAND) 

* `sensorType` type of the sensor used

#### `public void `[`setHand`](#class_hackberry_1ab9fca17070c7ccdd580a37ebc8bf4362)`(bool selectedHand)` 

Set the hand type

#### Parameters
* `selectedHand` hand type (RIGHT_HAND or LEFT_HAND)

#### `public void `[`setSensorType`](#class_hackberry_1a4fb59da11de874d11a4d02d6a58f2249)`(int sensorType)` 

Set the sensor type

#### Parameters
* `sensorType` type of the sensor used

# class `Hackberry_battery` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`Hackberry_battery`](#class_hackberry__battery_1a02c7a75fe41c6db3f1c0e3975c0ed120)`()` | Constructor of the Battery driver
`public void `[`init`](#class_hackberry__battery_1acf6cccb9feb8367945550ce7412fb1ce)`(unsigned char pinBattery)` | Initialize the Battery driver
`public unsigned char `[`read`](#class_hackberry__battery_1ae426f35d3a5200a91615a7fd545db1c5)`()` | read the level of the battery monitor
`public unsigned char `[`readAverage`](#class_hackberry__battery_1a115359aa42f398fccc538e0e68f0f311)`()` | Perform a battery monitor reading by averaging the result on 16 consecutive points

## Members

#### `public  `[`Hackberry_battery`](#class_hackberry__battery_1a02c7a75fe41c6db3f1c0e3975c0ed120)`()` 

Constructor of the Battery driver

#### `public void `[`init`](#class_hackberry__battery_1acf6cccb9feb8367945550ce7412fb1ce)`(unsigned char pinBattery)` 

Initialize the Battery driver

#### Parameters
* `pinBattery` analog input - pin of the battery monitoring system

#### `public unsigned char `[`read`](#class_hackberry__battery_1ae426f35d3a5200a91615a7fd545db1c5)`()` 

read the level of the battery monitor

#### Returns
lvl of battery (between 0 and 100%)

#### `public unsigned char `[`readAverage`](#class_hackberry__battery_1a115359aa42f398fccc538e0e68f0f311)`()` 

Perform a battery monitor reading by averaging the result on 16 consecutive points

#### Returns
average level of the battery (between 0 and 100%) on 16 consecutive acquisitions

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

# class `Hackberry_buttons` 

TODO : A6 and A7 are analog inputs. Can't use DigitalRead function on them --> replace them by GPIO ?

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`Hackberry_buttons`](#class_hackberry__buttons_1ade26f077e797bd61d2aa97c0449ecc4a)`()` | Constructor of the Buttons driver
`public void `[`init`](#class_hackberry__buttons_1a21349f639022e20beb96fcf7bef9f086)`(unsigned char pinCalib,unsigned char pinExtra,unsigned char pinThumb,unsigned char pinLock)` | Initialize the Buttons Driver
`public bool `[`isPressed`](#class_hackberry__buttons_1addd6dbd8fae3d50387db0c7276acbd70)`(unsigned char index)` | Get the current state of the button
`public bool `[`isPressedFor`](#class_hackberry__buttons_1a73d572213a06246cc8c24f2dde86027a)`(unsigned char index,unsigned long delay_ms)` | Check if the button is pressed since the programmed delay

## Members

#### `public  `[`Hackberry_buttons`](#class_hackberry__buttons_1ade26f077e797bd61d2aa97c0449ecc4a)`()` 

Constructor of the Buttons driver

#### `public void `[`init`](#class_hackberry__buttons_1a21349f639022e20beb96fcf7bef9f086)`(unsigned char pinCalib,unsigned char pinExtra,unsigned char pinThumb,unsigned char pinLock)` 

Initialize the Buttons Driver

#### Parameters
* `pinCalib` digital input - pin of the Calibration button (located at the top left of the hand) 

* `pinExtra` digital input - pin of the Extra button (located at the center left of the hand) 

* `pinThumb` digital input - pin of the Thumb button (located at the bottom left of the hand) 

* `pinLock` digital input - pin of the Lock button (located at the right of the hand)

#### `public bool `[`isPressed`](#class_hackberry__buttons_1addd6dbd8fae3d50387db0c7276acbd70)`(unsigned char index)` 

Get the current state of the button

#### Returns
true : button pressed / false : button released

#### `public bool `[`isPressedFor`](#class_hackberry__buttons_1a73d572213a06246cc8c24f2dde86027a)`(unsigned char index,unsigned long delay_ms)` 

Check if the button is pressed since the programmed delay

#### Parameters
* `delay_ms` programmed delay (in milliseconds)

#### Returns
true : button pressed / false : button released

# class `Hackberry_eeprom` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`Hackberry_eeprom`](#class_hackberry__eeprom_1afe1dc9cf88ea9aa3d913ca7370d28cbb)`()` | Constructor of the EEPROM driver (no pins required)
`public void `[`SetHand`](#class_hackberry__eeprom_1a8a49fe63204910351f0055e3ac6229ce)`(bool hand)` | Save the hand type in the eeprom 
`public bool `[`GetHand`](#class_hackberry__eeprom_1a448cfdef900d87616a56ac5f8cc65f8b)`()` | Get the hand type saved in the eeprom 
`public void `[`ChangeHand`](#class_hackberry__eeprom_1af4ff44f091bda3d64dd6a2fe7d97cd5a)`()` | 
`public void `[`SetMinServo`](#class_hackberry__eeprom_1a8c9135a9815d5502220f9bf872fe9cf1)`(unsigned char member,unsigned char value)` | Save the minimum position of a servomotor in the eeprom 
`public void `[`SetMaxServo`](#class_hackberry__eeprom_1af54c56b48f050e3dfa1d8c3a93551900)`(unsigned char member,unsigned char value)` | Save the maximum position of a servomotor in the eeprom 
`public unsigned char `[`GetMinServo`](#class_hackberry__eeprom_1ab46ddb9046cef0f840c670b83113d03f)`(unsigned char member)` | Get the minimum position of a servomotor saved in the eeprom 
`public unsigned char `[`GetMaxServo`](#class_hackberry__eeprom_1acf91b425532792eb470471e814588439)`(unsigned char member)` | Get the maximum position of a servomotor saved in the eeprom 
`public void `[`SetSensorType`](#class_hackberry__eeprom_1afd28816c1659cfe0a4696d9b1c0ebf36)`(unsigned char type)` | Save the sensor type in the eeprom 
`public unsigned char `[`GetSensorType`](#class_hackberry__eeprom_1a4ff981f7eabf153680ada60c4c53b950)`()` | Get the sensor type saved in the eeprom 
`public void `[`SetSensorMax`](#class_hackberry__eeprom_1aa97c8dbc4740fc811bbaacc5f9afef78)`(int value)` | Get the max sensor value saved in the eeprom 
`public int `[`GetSensorMax`](#class_hackberry__eeprom_1a027399d252411ddaf8820fd457391417)`()` | Get the min sensor value saved in the eeprom 
`public void `[`SetSensorMin`](#class_hackberry__eeprom_1a68f17c5abd1d2ec31f2f885d6c63c359)`(int value)` | Save the sensor maximum value in the eeprom 
`public int `[`GetSensorMin`](#class_hackberry__eeprom_1abbe399a1ddd87481be3fc91133370d41)`()` | Get the sensor minimum value saved in the eeprom 
`public void `[`printMemoryMap`](#class_hackberry__eeprom_1a4a027a699db54bf1d2e85331adfa039d)`()` | Display the memory map on the serial monitor (debug usage only)
`public void `[`printMemoryContent`](#class_hackberry__eeprom_1a963dc3c9408d904c68f38666fba46482)`()` | Display the memory content on the serial monitor (debug usage only)
`public void `[`SetMagicWord`](#class_hackberry__eeprom_1a0b289b74eef6b93adddf553ad8b9236d)`()` | Save the magic word in the eeprom Remark : The magic word is a predefined code save at the beginning of the eeprom memory. It is used to check if the memory had been previously initialized or not.
`public bool `[`IsMagicWordCorrect`](#class_hackberry__eeprom_1a8467572c3e33b034f0057388b61c5876)`()` | Check if the Magic Word is present in eeprom memory or not Remark : The magic word is a predefined code save at the beginning of the eeprom memory. It is used to check if the memory had been previously initialized or not.

## Members

#### `public  `[`Hackberry_eeprom`](#class_hackberry__eeprom_1afe1dc9cf88ea9aa3d913ca7370d28cbb)`()` 

Constructor of the EEPROM driver (no pins required)

#### `public void `[`SetHand`](#class_hackberry__eeprom_1a8a49fe63204910351f0055e3ac6229ce)`(bool hand)` 

Save the hand type in the eeprom 
#### Parameters
* `hand` RIGHT_HAND or LEFT_HAND

#### `public bool `[`GetHand`](#class_hackberry__eeprom_1a448cfdef900d87616a56ac5f8cc65f8b)`()` 

Get the hand type saved in the eeprom 
#### Returns
RIGHT_HAND or LEFT_HAND

#### `public void `[`ChangeHand`](#class_hackberry__eeprom_1af4ff44f091bda3d64dd6a2fe7d97cd5a)`()` 

#### `public void `[`SetMinServo`](#class_hackberry__eeprom_1a8c9135a9815d5502220f9bf872fe9cf1)`(unsigned char member,unsigned char value)` 

Save the minimum position of a servomotor in the eeprom 
#### Parameters
* `member` THUMB, INDEX or FINGERS 

* `value` minimum position (between 0 and 180 degrees)

#### `public void `[`SetMaxServo`](#class_hackberry__eeprom_1af54c56b48f050e3dfa1d8c3a93551900)`(unsigned char member,unsigned char value)` 

Save the maximum position of a servomotor in the eeprom 
#### Parameters
* `member` THUMB, INDEX or FINGERS 

* `value` maxmimum position (between 0 and 180 degrees)

#### `public unsigned char `[`GetMinServo`](#class_hackberry__eeprom_1ab46ddb9046cef0f840c670b83113d03f)`(unsigned char member)` 

Get the minimum position of a servomotor saved in the eeprom 
#### Parameters
* `member` THUMB, INDEX or FINGERS 

#### Returns
minimum position (between 0 and 180 degrees)

#### `public unsigned char `[`GetMaxServo`](#class_hackberry__eeprom_1acf91b425532792eb470471e814588439)`(unsigned char member)` 

Get the maximum position of a servomotor saved in the eeprom 
#### Parameters
* `member` THUMB, INDEX or FINGERS 

#### Returns
maximum position (between 0 and 180 degrees)

#### `public void `[`SetSensorType`](#class_hackberry__eeprom_1afd28816c1659cfe0a4696d9b1c0ebf36)`(unsigned char type)` 

Save the sensor type in the eeprom 
#### Parameters
* `type` type of the sensor (TYPE_IR_SENSOR , TYPE_EMG_SENSOR, etc..)

#### `public unsigned char `[`GetSensorType`](#class_hackberry__eeprom_1a4ff981f7eabf153680ada60c4c53b950)`()` 

Get the sensor type saved in the eeprom 
#### Returns
type of the sensor (TYPE_IR_SENSOR , TYPE_EMG_SENSOR, etc..)

#### `public void `[`SetSensorMax`](#class_hackberry__eeprom_1aa97c8dbc4740fc811bbaacc5f9afef78)`(int value)` 

Get the max sensor value saved in the eeprom 
#### Returns
sensor max sensor value (MAX_ADC by default)

#### `public int `[`GetSensorMax`](#class_hackberry__eeprom_1a027399d252411ddaf8820fd457391417)`()` 

Get the min sensor value saved in the eeprom 
#### Returns
sensor min sensor value (MIN_ADC by default)

#### `public void `[`SetSensorMin`](#class_hackberry__eeprom_1a68f17c5abd1d2ec31f2f885d6c63c359)`(int value)` 

Save the sensor maximum value in the eeprom 
#### Parameters
* `value` max sensor value (MIN_ADC by default)

#### `public int `[`GetSensorMin`](#class_hackberry__eeprom_1abbe399a1ddd87481be3fc91133370d41)`()` 

Get the sensor minimum value saved in the eeprom 
#### Returns
sensor min value (MAX_ADC by default)

#### `public void `[`printMemoryMap`](#class_hackberry__eeprom_1a4a027a699db54bf1d2e85331adfa039d)`()` 

Display the memory map on the serial monitor (debug usage only)

#### `public void `[`printMemoryContent`](#class_hackberry__eeprom_1a963dc3c9408d904c68f38666fba46482)`()` 

Display the memory content on the serial monitor (debug usage only)

#### `public void `[`SetMagicWord`](#class_hackberry__eeprom_1a0b289b74eef6b93adddf553ad8b9236d)`()` 

Save the magic word in the eeprom Remark : The magic word is a predefined code save at the beginning of the eeprom memory. It is used to check if the memory had been previously initialized or not.

#### `public bool `[`IsMagicWordCorrect`](#class_hackberry__eeprom_1a8467572c3e33b034f0057388b61c5876)`()` 

Check if the Magic Word is present in eeprom memory or not Remark : The magic word is a predefined code save at the beginning of the eeprom memory. It is used to check if the memory had been previously initialized or not.

#### Returns
true if correct. false otherwise

# class `Hackberry_hand` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`Hackberry_buttons`](#class_hackberry__buttons)` `[`buttons`](#class_hackberry__hand_1ad86e268cc7a90a219aeb45dbc2f76465) | 
`public `[`Hackberry_servos`](#class_hackberry__servos)` `[`servos`](#class_hackberry__hand_1a57e066b8b399fdf50403a09ce5d38ede) | 
`public `[`Hackberry_sensor`](#class_hackberry__sensor)` `[`sensor`](#class_hackberry__hand_1ac37713b70fd56399e05d93562362207b) | 
`public `[`Hackberry_eeprom`](#class_hackberry__eeprom)` `[`eeprom`](#class_hackberry__hand_1a11cfe104fccdf174591c61885eb736cb) | 
`public `[`Hackberry_battery`](#class_hackberry__battery)` `[`battery`](#class_hackberry__hand_1ab30ab536256334c5863fa208a50a1ac6) | 
`public `[`Hackberry_bluetooth`](#class_hackberry__bluetooth)` `[`bluetooth`](#class_hackberry__hand_1ab36cc65f0bc107ea90470a23b64d983a) | 
`public  `[`Hackberry_hand`](#class_hackberry__hand_1ad13d7782d0e1d9928e4571468a892137)`()` | Constructor : map all the IOs to drivers
`public void `[`init`](#class_hackberry__hand_1ab4ba636d5a752f247f343529ad7c4fb1)`()` | Initialize the [Hackberry](#class_hackberry) Hand
`public Hackberry_Mode `[`getMode`](#class_hackberry__hand_1af0ba7e7817b3a950758189a94eaedc27)`()` | 
`public void `[`setMode`](#class_hackberry__hand_1a58220cfe94fa46bd735117df2da13276)`(Hackberry_Mode mode)` | 
`public void `[`startSensorCalibration`](#class_hackberry__hand_1a4458938dee8c67e24f0bdb89ec971b23)`()` | 
`public void `[`stopSensorCalibration`](#class_hackberry__hand_1ac0e0bca03d316d45d122af6f6769cc11)`()` | 
`public bool `[`isSensorCalibrationEnabled`](#class_hackberry__hand_1a3e110f673de9a26165f66a33e35c5d6d)`()` | 
`public unsigned long `[`getSensorCalibrationTime`](#class_hackberry__hand_1a8949f05a2cf809c1a9440e13988923ba)`()` | 
`public unsigned int `[`getServosCalibrationStep`](#class_hackberry__hand_1a4f655e735023c36531326b0fbc5dc223)`()` | 
`public void `[`startServosCalibration`](#class_hackberry__hand_1ae6ffeda68b7710f45d18d71fed566533)`()` | 
`public void `[`nextServosCalibration`](#class_hackberry__hand_1a91aaa90d5bfbd4fa16f06afe989ec8ba)`()` | 
`public void `[`stopServosCalibration`](#class_hackberry__hand_1a8727b89475a3c4cf73776d25452caff9)`()` | 

## Members

#### `public `[`Hackberry_buttons`](#class_hackberry__buttons)` `[`buttons`](#class_hackberry__hand_1ad86e268cc7a90a219aeb45dbc2f76465) 

#### `public `[`Hackberry_servos`](#class_hackberry__servos)` `[`servos`](#class_hackberry__hand_1a57e066b8b399fdf50403a09ce5d38ede) 

#### `public `[`Hackberry_sensor`](#class_hackberry__sensor)` `[`sensor`](#class_hackberry__hand_1ac37713b70fd56399e05d93562362207b) 

#### `public `[`Hackberry_eeprom`](#class_hackberry__eeprom)` `[`eeprom`](#class_hackberry__hand_1a11cfe104fccdf174591c61885eb736cb) 

#### `public `[`Hackberry_battery`](#class_hackberry__battery)` `[`battery`](#class_hackberry__hand_1ab30ab536256334c5863fa208a50a1ac6) 

#### `public `[`Hackberry_bluetooth`](#class_hackberry__bluetooth)` `[`bluetooth`](#class_hackberry__hand_1ab36cc65f0bc107ea90470a23b64d983a) 

#### `public  `[`Hackberry_hand`](#class_hackberry__hand_1ad13d7782d0e1d9928e4571468a892137)`()` 

Constructor : map all the IOs to drivers

#### `public void `[`init`](#class_hackberry__hand_1ab4ba636d5a752f247f343529ad7c4fb1)`()` 

Initialize the [Hackberry](#class_hackberry) Hand

#### Parameters
* `selectedHand` Direction of the hand (RIGHT_HAND or LEFT_HAND)

#### `public Hackberry_Mode `[`getMode`](#class_hackberry__hand_1af0ba7e7817b3a950758189a94eaedc27)`()` 

#### `public void `[`setMode`](#class_hackberry__hand_1a58220cfe94fa46bd735117df2da13276)`(Hackberry_Mode mode)` 

#### `public void `[`startSensorCalibration`](#class_hackberry__hand_1a4458938dee8c67e24f0bdb89ec971b23)`()` 

#### `public void `[`stopSensorCalibration`](#class_hackberry__hand_1ac0e0bca03d316d45d122af6f6769cc11)`()` 

#### `public bool `[`isSensorCalibrationEnabled`](#class_hackberry__hand_1a3e110f673de9a26165f66a33e35c5d6d)`()` 

#### `public unsigned long `[`getSensorCalibrationTime`](#class_hackberry__hand_1a8949f05a2cf809c1a9440e13988923ba)`()` 

#### `public unsigned int `[`getServosCalibrationStep`](#class_hackberry__hand_1a4f655e735023c36531326b0fbc5dc223)`()` 

#### `public void `[`startServosCalibration`](#class_hackberry__hand_1ae6ffeda68b7710f45d18d71fed566533)`()` 

#### `public void `[`nextServosCalibration`](#class_hackberry__hand_1a91aaa90d5bfbd4fa16f06afe989ec8ba)`()` 

#### `public void `[`stopServosCalibration`](#class_hackberry__hand_1a8727b89475a3c4cf73776d25452caff9)`()` 

# class `Hackberry_sensor` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`Hackberry_sensor`](#class_hackberry__sensor_1a3edeb93c9bc0fddd5a34c6d40661a8aa)`()` | Constructor
`public void `[`init`](#class_hackberry__sensor_1a0b0c799d547fdb7393f73df9576fcea4)`(unsigned char pin1,unsigned char pin2,unsigned char pin3)` | 
`public int `[`read`](#class_hackberry__sensor_1ad797e2cc0c0e3a5315eb3fa14a914b67)`()` | read the value of the sensor
`public int `[`readAverage`](#class_hackberry__sensor_1aeca2c739d7acaae0ea17b5f19385e95d)`()` | Perform a sensor reading by averaging the result on 16 consecutive points
`public int `[`readRaw`](#class_hackberry__sensor_1a051dc5588e1e3f8e6c62dbe459eaa018)`()` | 
`public int `[`readRawAverage`](#class_hackberry__sensor_1a2e9d41d5f8f50e6e337933e51dcda279)`()` | 
`public void `[`calibrate`](#class_hackberry__sensor_1a295a59bb45e3a3ff0a2cb8718b507912)`(int sensorMin,int sensorMax)` | 
`public void `[`setSensorType`](#class_hackberry__sensor_1a14a5367471a1a9be30017cf9e767295e)`(unsigned char sensorType)` | 

## Members

#### `public  `[`Hackberry_sensor`](#class_hackberry__sensor_1a3edeb93c9bc0fddd5a34c6d40661a8aa)`()` 

Constructor

#### `public void `[`init`](#class_hackberry__sensor_1a0b0c799d547fdb7393f73df9576fcea4)`(unsigned char pin1,unsigned char pin2,unsigned char pin3)` 

#### `public int `[`read`](#class_hackberry__sensor_1ad797e2cc0c0e3a5315eb3fa14a914b67)`()` 

read the value of the sensor

#### Returns
sensor value read

#### `public int `[`readAverage`](#class_hackberry__sensor_1aeca2c739d7acaae0ea17b5f19385e95d)`()` 

Perform a sensor reading by averaging the result on 16 consecutive points

#### Returns
average value of the sensor on 16 consecutive acquisitions

#### `public int `[`readRaw`](#class_hackberry__sensor_1a051dc5588e1e3f8e6c62dbe459eaa018)`()` 

#### `public int `[`readRawAverage`](#class_hackberry__sensor_1a2e9d41d5f8f50e6e337933e51dcda279)`()` 

#### `public void `[`calibrate`](#class_hackberry__sensor_1a295a59bb45e3a3ff0a2cb8718b507912)`(int sensorMin,int sensorMax)` 

#### `public void `[`setSensorType`](#class_hackberry__sensor_1a14a5367471a1a9be30017cf9e767295e)`(unsigned char sensorType)` 

# class `Hackberry_servos` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`Hackberry_servos`](#class_hackberry__servos_1a164c9f3cf2385c23ad2e4a1c87276e21)`()` | Constructor of the Servomotor Driver
`public void `[`init`](#class_hackberry__servos_1a4999e6731c7561f4c5e075e0708bb911)`(unsigned char indexPin,unsigned char thumbPin,unsigned char fingersPin)` | Initialize the Servomotor driver 
`public void `[`setHand`](#class_hackberry__servos_1af878e5d11a6fc28d741c7f4a6ba5dce1)`(bool selectedHand)` | Set the hand used
`public bool `[`getHand`](#class_hackberry__servos_1a83687179d15807441d3752233447cd7f)`()` | 
`public void `[`changeHand`](#class_hackberry__servos_1a1906684a476772ca7f97551522106687)`()` | Change the hand used (useful to change the servomotors direction)
`public void `[`setSpeed`](#class_hackberry__servos_1ae7faa7af572303116ae4621f11426bf6)`(unsigned char speed)` | Set the speed of the servomotors
`public unsigned char `[`getSpeed`](#class_hackberry__servos_1a41ea1d95dae4e499283a1537bbb0f63c)`()` | Get the speed of the servomotors
`public void `[`move`](#class_hackberry__servos_1ad960c48c0c21bc3563af966b93aeee02)`(unsigned char member,int position,bool waitEnabled)` | Move one of the members of the hand (Absolute move) 
`public void `[`relativeMove`](#class_hackberry__servos_1a0154710a319e122a532cc78893039889)`(unsigned char member,int degree,bool waitEnabled)` | Move one of the members of the hand (Relative move) 
`public void `[`relativeOpen`](#class_hackberry__servos_1a2ca6f3b0e460345ff56f3b577583cffb)`(unsigned char member,int degree,bool waitEnabled)` | Open one of the members of the hand (Relative move) 
`public void `[`relativeClose`](#class_hackberry__servos_1ac09c73c11c6285fef6defb8a57eab0a2)`(unsigned char member,int degree,bool waitEnabled)` | Close one of the members of the hand (Relative move) 
`public void `[`open`](#class_hackberry__servos_1a8908df712ddcb7b96fdeafe622259253)`(unsigned char member)` | Put one of the hand members to be in the open position
`public void `[`close`](#class_hackberry__servos_1a4b8bbabb5e08b4195b2772637ff1e2c0)`(unsigned char member)` | Put one of the hand members to be in the closed position
`public void `[`openAll`](#class_hackberry__servos_1a09904d5ddcce7d46f2bb5c23cb02bccd)`()` | Put the whole hand in open position
`public void `[`closeAll`](#class_hackberry__servos_1a6cb2a60387248d6da1ac13da28e6ee00)`()` | Put the whole hand in closed position
`public void `[`forceMove`](#class_hackberry__servos_1a709ab3e705de82688beb2408d8adbbbf)`(unsigned char member,int position)` | move one of the members of the hand (Absolute move) 
`public void `[`forceRelativeMove`](#class_hackberry__servos_1a57a9796b56e80c1e699c225d0d38d7a1)`(unsigned char member,int position)` | Force Move one of the members of the hand (Relative move) 
`public void `[`forceRelativeOpen`](#class_hackberry__servos_1a080aa7489e54fc2f103839ac08802bc2)`(unsigned char member,int degree)` | Force Open one of the members of the hand (Relative move) 
`public void `[`forceRelativeClose`](#class_hackberry__servos_1a4a73462e07391ead21e6e968a78fd7de)`(unsigned char member,int degree)` | Force Close one of the members of the hand (Relative move) 
`public void `[`setLimitPositions`](#class_hackberry__servos_1a80e58aa0790fd153f725cae297e853be)`(unsigned char member,unsigned char limit1,unsigned char limit2)` | Set the two limit positions of a servomotor as open and close position (depending on selected hand)
`public unsigned char `[`getPosition`](#class_hackberry__servos_1a5ce63012fb30c6f7925e933e61e3c87c)`(unsigned char member)` | Get the last position of a servomotor
`public unsigned char `[`getOpenPosition`](#class_hackberry__servos_1a3f6e5bf2852ca654530999c107c1a99d)`(unsigned char member)` | Get the open position of a servomotor
`public unsigned char `[`getClosePosition`](#class_hackberry__servos_1ae0540dce1f392797ce801aa3b2b30c4f)`(unsigned char member)` | Get the close position of a servomotor
`public void `[`lockMember`](#class_hackberry__servos_1a03e2677ef5178f3af13c5ab54425b43c)`(unsigned char member)` | Lock a member (the member can't move anymore)
`public void `[`unlockMember`](#class_hackberry__servos_1a1d07300942396558f1107918a33c4660)`(unsigned char member)` | Unlock a member (the member can move)

## Members

#### `public  `[`Hackberry_servos`](#class_hackberry__servos_1a164c9f3cf2385c23ad2e4a1c87276e21)`()` 

Constructor of the Servomotor Driver

#### `public void `[`init`](#class_hackberry__servos_1a4999e6731c7561f4c5e075e0708bb911)`(unsigned char indexPin,unsigned char thumbPin,unsigned char fingersPin)` 

Initialize the Servomotor driver 
#### Parameters
* `indexPin` Digital Output - Pin of Index servomotor 

* `thumbPin` Digital Output - Pin of Thumb servomotor 

* `fingersPin` Digital Output - Pin of Fingers servomotor

#### `public void `[`setHand`](#class_hackberry__servos_1af878e5d11a6fc28d741c7f4a6ba5dce1)`(bool selectedHand)` 

Set the hand used

#### Parameters
* `selectedHand` true (RIGHT_HAND) or false (LEFT_HAND)

#### `public bool `[`getHand`](#class_hackberry__servos_1a83687179d15807441d3752233447cd7f)`()` 

#### `public void `[`changeHand`](#class_hackberry__servos_1a1906684a476772ca7f97551522106687)`()` 

Change the hand used (useful to change the servomotors direction)

#### `public void `[`setSpeed`](#class_hackberry__servos_1ae7faa7af572303116ae4621f11426bf6)`(unsigned char speed)` 

Set the speed of the servomotors

#### Parameters
* `speed` speed required (from 1 to 255)

#### `public unsigned char `[`getSpeed`](#class_hackberry__servos_1a41ea1d95dae4e499283a1537bbb0f63c)`()` 

Get the speed of the servomotors

#### Returns
speed of servomotors (from 1 to 255)

#### `public void `[`move`](#class_hackberry__servos_1ad960c48c0c21bc3563af966b93aeee02)`(unsigned char member,int position,bool waitEnabled)` 

Move one of the members of the hand (Absolute move) 
#### Parameters
* `membre` Member to move (THUMB, INDEX or FINGERS) 

* `position` Desired position for the member 

* `waitEnabled` true : wait the end of the move to do another action

#### `public void `[`relativeMove`](#class_hackberry__servos_1a0154710a319e122a532cc78893039889)`(unsigned char member,int degree,bool waitEnabled)` 

Move one of the members of the hand (Relative move) 
#### Parameters
* `membre` Member to move (THUMB, INDEX or FINGERS) 

* `degree` number of rotation degree (between -180 and 180°) 

* `waitEnabled` true : wait the end of the move to do another action

#### `public void `[`relativeOpen`](#class_hackberry__servos_1a2ca6f3b0e460345ff56f3b577583cffb)`(unsigned char member,int degree,bool waitEnabled)` 

Open one of the members of the hand (Relative move) 
#### Parameters
* `membre` Member to move (THUMB, INDEX or FINGERS) 

* `degree` number of rotation degree (between 0 and 180°) 

* `waitEnabled` true : wait the end of the move to do another action

#### `public void `[`relativeClose`](#class_hackberry__servos_1ac09c73c11c6285fef6defb8a57eab0a2)`(unsigned char member,int degree,bool waitEnabled)` 

Close one of the members of the hand (Relative move) 
#### Parameters
* `membre` Member to move (THUMB, INDEX or FINGERS) 

* `degree` number of rotation degree (between 0 and 180°) 

* `waitEnabled` true : wait the end of the move to do another action

#### `public void `[`open`](#class_hackberry__servos_1a8908df712ddcb7b96fdeafe622259253)`(unsigned char member)` 

Put one of the hand members to be in the open position

#### Parameters
* `member` Member to open (THUMB, INDEX or FINGERS)

#### `public void `[`close`](#class_hackberry__servos_1a4b8bbabb5e08b4195b2772637ff1e2c0)`(unsigned char member)` 

Put one of the hand members to be in the closed position

#### Parameters
* `member` Member to close (THUMB, INDEX or FINGERS)

#### `public void `[`openAll`](#class_hackberry__servos_1a09904d5ddcce7d46f2bb5c23cb02bccd)`()` 

Put the whole hand in open position

#### `public void `[`closeAll`](#class_hackberry__servos_1a6cb2a60387248d6da1ac13da28e6ee00)`()` 

Put the whole hand in closed position

#### `public void `[`forceMove`](#class_hackberry__servos_1a709ab3e705de82688beb2408d8adbbbf)`(unsigned char member,int position)` 

move one of the members of the hand (Absolute move) 
#### Parameters
* `membre` Member to move (THUMB, INDEX or FINGERS) 

* `position` Desired position for the member 

* `waitEnabled` true : wait the end of the move to do another action

#### `public void `[`forceRelativeMove`](#class_hackberry__servos_1a57a9796b56e80c1e699c225d0d38d7a1)`(unsigned char member,int position)` 

Force Move one of the members of the hand (Relative move) 
#### Parameters
* `membre` Member to move (THUMB, INDEX or FINGERS) 

* `degree` number of rotation degree (between -180 and 180°) 

* `waitEnabled` true : wait the end of the move to do another action

#### `public void `[`forceRelativeOpen`](#class_hackberry__servos_1a080aa7489e54fc2f103839ac08802bc2)`(unsigned char member,int degree)` 

Force Open one of the members of the hand (Relative move) 
#### Parameters
* `membre` Member to move (THUMB, INDEX or FINGERS) 

* `degree` number of rotation degree (between 0 and 180°) 

* `waitEnabled` true : wait the end of the move to do another action

#### `public void `[`forceRelativeClose`](#class_hackberry__servos_1a4a73462e07391ead21e6e968a78fd7de)`(unsigned char member,int degree)` 

Force Close one of the members of the hand (Relative move) 
#### Parameters
* `membre` Member to move (THUMB, INDEX or FINGERS) 

* `degree` number of rotation degree (between 0 and 180°) 

* `waitEnabled` true : wait the end of the move to do another action

#### `public void `[`setLimitPositions`](#class_hackberry__servos_1a80e58aa0790fd153f725cae297e853be)`(unsigned char member,unsigned char limit1,unsigned char limit2)` 

Set the two limit positions of a servomotor as open and close position (depending on selected hand)

#### Parameters
* `member` Member required (THUMB, INDEX or FINGERS) 

#### Returns
close position of the member

#### `public unsigned char `[`getPosition`](#class_hackberry__servos_1a5ce63012fb30c6f7925e933e61e3c87c)`(unsigned char member)` 

Get the last position of a servomotor

#### Parameters
* `member` Member required (THUMB, INDEX or FINGERS) 

#### Returns
last position of the member

#### `public unsigned char `[`getOpenPosition`](#class_hackberry__servos_1a3f6e5bf2852ca654530999c107c1a99d)`(unsigned char member)` 

Get the open position of a servomotor

#### Parameters
* `member` Member required (THUMB, INDEX or FINGERS) 

#### Returns
open position of the member

#### `public unsigned char `[`getClosePosition`](#class_hackberry__servos_1ae0540dce1f392797ce801aa3b2b30c4f)`(unsigned char member)` 

Get the close position of a servomotor

#### Parameters
* `member` Member required (THUMB, INDEX or FINGERS) 

#### Returns
close position of the member

#### `public void `[`lockMember`](#class_hackberry__servos_1a03e2677ef5178f3af13c5ab54425b43c)`(unsigned char member)` 

Lock a member (the member can't move anymore)

#### Parameters
* `member` Member required (THUMB, INDEX or FINGERS)

#### `public void `[`unlockMember`](#class_hackberry__servos_1a1d07300942396558f1107918a33c4660)`(unsigned char member)` 

Unlock a member (the member can move)

#### Parameters
* `member` Member required (THUMB, INDEX or FINGERS)

# class `HC06` 

```
class HC06
  : public IBluetoothAT
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`HC06`](#class_h_c06_1abece02d337fa5fdae9cbd5e485ef72b7)`(`[`BluetoothData`](#class_bluetooth_data)` * BT)` | 
`public inline virtual bool `[`setName`](#class_h_c06_1a093e54ea426a0388405322e2d634cc35)`(String name)` | Set the bluetooth module name 
`public inline virtual bool `[`setPassword`](#class_h_c06_1ae43b9cecf6f665d640fc3717c022234a)`(String password)` | Set the password of the bluetooth module 
`public inline virtual bool `[`setBaud`](#class_h_c06_1ac039032accf4884e33a791b5b75c68c7)`(unsigned long baudrate)` | Set the bluetooth speed communication

## Members

#### `public inline  `[`HC06`](#class_h_c06_1abece02d337fa5fdae9cbd5e485ef72b7)`(`[`BluetoothData`](#class_bluetooth_data)` * BT)` 

#### `public inline virtual bool `[`setName`](#class_h_c06_1a093e54ea426a0388405322e2d634cc35)`(String name)` 

Set the bluetooth module name 
#### Parameters
* `name` Name to apply

#### `public inline virtual bool `[`setPassword`](#class_h_c06_1ae43b9cecf6f665d640fc3717c022234a)`(String password)` 

Set the password of the bluetooth module 
#### Parameters
* `password` to apply 

#### Returns
true if password is correctly set, false otherwise

#### `public inline virtual bool `[`setBaud`](#class_h_c06_1ac039032accf4884e33a791b5b75c68c7)`(unsigned long baudrate)` 

Set the bluetooth speed communication

#### Parameters
* `baudrate` speed to apply

# class `HM11` 

```
class HM11
  : public IBluetoothAT
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`HM11`](#class_h_m11_1a76ce2c5181682649852fdc436df7ba95)`(`[`BluetoothData`](#class_bluetooth_data)` * BT)` | 
`public inline virtual bool `[`setName`](#class_h_m11_1a4d9208bd7f2066e6876772161d8c5c6c)`(String name)` | Set the bluetooth module name 
`public inline virtual bool `[`setPassword`](#class_h_m11_1a8af0f80e2ed7d506b3d8dc01f84a5000)`(String password)` | Set the password of the bluetooth module 
`public inline virtual bool `[`setBaud`](#class_h_m11_1a4ecdec33ec767b83f74a73874262df82)`(unsigned long baudrate)` | Set the bluetooth speed communication

## Members

#### `public inline  `[`HM11`](#class_h_m11_1a76ce2c5181682649852fdc436df7ba95)`(`[`BluetoothData`](#class_bluetooth_data)` * BT)` 

#### `public inline virtual bool `[`setName`](#class_h_m11_1a4d9208bd7f2066e6876772161d8c5c6c)`(String name)` 

Set the bluetooth module name 
#### Parameters
* `name` Name to apply

#### `public inline virtual bool `[`setPassword`](#class_h_m11_1a8af0f80e2ed7d506b3d8dc01f84a5000)`(String password)` 

Set the password of the bluetooth module 
#### Parameters
* `password` to apply 

#### Returns
true if password is correctly set, false otherwise

#### `public inline virtual bool `[`setBaud`](#class_h_m11_1a4ecdec33ec767b83f74a73874262df82)`(unsigned long baudrate)` 

Set the bluetooth speed communication

#### Parameters
* `baudrate` speed to apply

# class `IBluetoothAT` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`IBluetoothAT`](#class_i_bluetooth_a_t_1a8af456d925e050331d50da0851cec79e)`(`[`BluetoothData`](#class_bluetooth_data)` * BT)` | 
`public virtual bool `[`setName`](#class_i_bluetooth_a_t_1a35dc922f7f6a892bf55322a6fcf2ea5f)`(String name)` | Set the bluetooth module name 
`public virtual bool `[`setPassword`](#class_i_bluetooth_a_t_1a4d4f5f1538ffb911f98a44d32412f1f7)`(String password)` | Set the password of the bluetooth module 
`public virtual bool `[`setBaud`](#class_i_bluetooth_a_t_1a587a64361ede97ee1db890ef56526be7)`(unsigned long baudrate)` | Set the bluetooth speed communication
`protected `[`BluetoothData`](#class_bluetooth_data)` * `[`BT`](#class_i_bluetooth_a_t_1a9f7219bec1f39df5be921eb1b1f4f568) | 

## Members

#### `public inline  `[`IBluetoothAT`](#class_i_bluetooth_a_t_1a8af456d925e050331d50da0851cec79e)`(`[`BluetoothData`](#class_bluetooth_data)` * BT)` 

#### `public virtual bool `[`setName`](#class_i_bluetooth_a_t_1a35dc922f7f6a892bf55322a6fcf2ea5f)`(String name)` 

Set the bluetooth module name 
#### Parameters
* `name` Name to apply

#### `public virtual bool `[`setPassword`](#class_i_bluetooth_a_t_1a4d4f5f1538ffb911f98a44d32412f1f7)`(String password)` 

Set the password of the bluetooth module 
#### Parameters
* `password` to apply 

#### Returns
true if password is correctly set, false otherwise

#### `public virtual bool `[`setBaud`](#class_i_bluetooth_a_t_1a587a64361ede97ee1db890ef56526be7)`(unsigned long baudrate)` 

Set the bluetooth speed communication

#### Parameters
* `baudrate` speed to apply

#### `protected `[`BluetoothData`](#class_bluetooth_data)` * `[`BT`](#class_i_bluetooth_a_t_1a9f7219bec1f39df5be921eb1b1f4f568) 

# class `IRSensor` 

```
class IRSensor
  : public ISensor
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`IRSensor`](#class_i_r_sensor_1a7052d531d599b15b5c246e98cb425a72)`(unsigned char pin)` | 
`public inline virtual int `[`read`](#class_i_r_sensor_1aeddfab3224beb1a20cfa954bd5baab39)`()` | 

## Members

#### `public inline  `[`IRSensor`](#class_i_r_sensor_1a7052d531d599b15b5c246e98cb425a72)`(unsigned char pin)` 

#### `public inline virtual int `[`read`](#class_i_r_sensor_1aeddfab3224beb1a20cfa954bd5baab39)`()` 

# class `ISensor` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`ISensor`](#class_i_sensor_1a76ff7396e26cd605508367325dd070ab)`()` | 
`public inline int `[`readAverage`](#class_i_sensor_1afc6da18524b5625a95a0dd441e7a4819)`()` | 
`public virtual int `[`read`](#class_i_sensor_1abbe2044e3af09c6c4c3c9b949a6b63d9)`()` | 

## Members

#### `public inline  `[`ISensor`](#class_i_sensor_1a76ff7396e26cd605508367325dd070ab)`()` 

#### `public inline int `[`readAverage`](#class_i_sensor_1afc6da18524b5625a95a0dd441e7a4819)`()` 

#### `public virtual int `[`read`](#class_i_sensor_1abbe2044e3af09c6c4c3c9b949a6b63d9)`()` 

# class `Routine_battery` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`Routine_battery`](#class_routine__battery_1af3308d89a4a88355e3e440a55c4659f6)`()` | 
`public void `[`init`](#class_routine__battery_1a90b8d4f712d32ccb0440c73f6c228c89)`(`[`Hackberry_hand`](#class_hackberry__hand)` * hand)` | 
`public void `[`execute`](#class_routine__battery_1a20aa88e2c81de3cbe1eaaedf254816ba)`()` | 

## Members

#### `public  `[`Routine_battery`](#class_routine__battery_1af3308d89a4a88355e3e440a55c4659f6)`()` 

#### `public void `[`init`](#class_routine__battery_1a90b8d4f712d32ccb0440c73f6c228c89)`(`[`Hackberry_hand`](#class_hackberry__hand)` * hand)` 

#### `public void `[`execute`](#class_routine__battery_1a20aa88e2c81de3cbe1eaaedf254816ba)`()` 

# class `Routine_bluetooth` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`Routine_bluetooth`](#class_routine__bluetooth_1aa3aab3751688655d113ad7e5df9ecb14)`()` | 
`public void `[`init`](#class_routine__bluetooth_1a2dc8162ec90abed7fa7e56e215e61a9e)`(`[`Hackberry_hand`](#class_hackberry__hand)` * hand)` | Initialize the bluetooth routine
`public void `[`start`](#class_routine__bluetooth_1a0ff2e99d5a5324d0efe3a7b09b42e2cf)`()` | Start the bluetooth module
`public void `[`stop`](#class_routine__bluetooth_1acc104660c42f5b13b98ffb21efca7631)`()` | Stop the bluetooth module
`public void `[`execute`](#class_routine__bluetooth_1aed4af17afec1df77df7b2542f6fe21a3)`()` | Execute the Bluetooth Routine main code

## Members

#### `public  `[`Routine_bluetooth`](#class_routine__bluetooth_1aa3aab3751688655d113ad7e5df9ecb14)`()` 

#### `public void `[`init`](#class_routine__bluetooth_1a2dc8162ec90abed7fa7e56e215e61a9e)`(`[`Hackberry_hand`](#class_hackberry__hand)` * hand)` 

Initialize the bluetooth routine

#### Parameters
* `hand` [Hackberry_hand](#class_hackberry__hand) object that contains all the hackberry drivers to use

#### `public void `[`start`](#class_routine__bluetooth_1a0ff2e99d5a5324d0efe3a7b09b42e2cf)`()` 

Start the bluetooth module

#### `public void `[`stop`](#class_routine__bluetooth_1acc104660c42f5b13b98ffb21efca7631)`()` 

Stop the bluetooth module

#### `public void `[`execute`](#class_routine__bluetooth_1aed4af17afec1df77df7b2542f6fe21a3)`()` 

Execute the Bluetooth Routine main code

# class `Routine_buttons` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`Routine_buttons`](#class_routine__buttons_1a6eff4f2a8bd41ffa112b216e1c48a08b)`()` | 
`public void `[`init`](#class_routine__buttons_1ae4c8cfc83f2c399b1fc95e71912911d6)`(`[`Hackberry_hand`](#class_hackberry__hand)` * hand)` | 
`public void `[`execute`](#class_routine__buttons_1af3d142feb0079f3fbb72da0f1384394b)`()` | 

## Members

#### `public  `[`Routine_buttons`](#class_routine__buttons_1a6eff4f2a8bd41ffa112b216e1c48a08b)`()` 

#### `public void `[`init`](#class_routine__buttons_1ae4c8cfc83f2c399b1fc95e71912911d6)`(`[`Hackberry_hand`](#class_hackberry__hand)` * hand)` 

#### `public void `[`execute`](#class_routine__buttons_1af3d142feb0079f3fbb72da0f1384394b)`()` 

# class `Routine_calibration_sensor` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`Routine_calibration_sensor`](#class_routine__calibration__sensor_1a1e4a47ef84d834294130ca2e73983746)`()` | 
`public void `[`init`](#class_routine__calibration__sensor_1acf39f7e09ca1fb46080fcdc8e655b6d2)`(`[`Hackberry_hand`](#class_hackberry__hand)` * hand)` | Initialize the sensor calibration routine
`public void `[`execute`](#class_routine__calibration__sensor_1a4bf595c8cc70907af6d69a6cffe748a0)`()` | Execute the sensor calibration routine main code

## Members

#### `public  `[`Routine_calibration_sensor`](#class_routine__calibration__sensor_1a1e4a47ef84d834294130ca2e73983746)`()` 

#### `public void `[`init`](#class_routine__calibration__sensor_1acf39f7e09ca1fb46080fcdc8e655b6d2)`(`[`Hackberry_hand`](#class_hackberry__hand)` * hand)` 

Initialize the sensor calibration routine

#### Parameters
* `hand` [Hackberry_hand](#class_hackberry__hand) object that contains all the hackberry drivers to use

#### `public void `[`execute`](#class_routine__calibration__sensor_1a4bf595c8cc70907af6d69a6cffe748a0)`()` 

Execute the sensor calibration routine main code

# class `Routine_calibration_servos` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`Routine_calibration_servos`](#class_routine__calibration__servos_1a1544f940db653eb2db1c235ebe546dd7)`()` | 
`public void `[`init`](#class_routine__calibration__servos_1a4801b571a6db73355bffac776771f12b)`(`[`Hackberry_hand`](#class_hackberry__hand)` * hand)` | Initialize the calibration servos routine
`public void `[`execute`](#class_routine__calibration__servos_1a6843bdbeae273352ec95a4c53b93d258)`()` | Execute the calibration servos main code
`public void `[`start`](#class_routine__calibration__servos_1a9d99b76cdcb0be79e9cb3cf6d5ef1074)`()` | Start the calibration sequence
`public void `[`end`](#class_routine__calibration__servos_1a89bba9aee1e86501461bf5a9c852581b)`()` | End of the calibration sequence
`public void `[`calibration`](#class_routine__calibration__servos_1a002e54d6d37b1f033ac087deacdc252a)`()` | 

## Members

#### `public  `[`Routine_calibration_servos`](#class_routine__calibration__servos_1a1544f940db653eb2db1c235ebe546dd7)`()` 

#### `public void `[`init`](#class_routine__calibration__servos_1a4801b571a6db73355bffac776771f12b)`(`[`Hackberry_hand`](#class_hackberry__hand)` * hand)` 

Initialize the calibration servos routine

#### Parameters
* `hand` [Hackberry_hand](#class_hackberry__hand) object that contains all the hackberry drivers to use

#### `public void `[`execute`](#class_routine__calibration__servos_1a6843bdbeae273352ec95a4c53b93d258)`()` 

Execute the calibration servos main code

#### `public void `[`start`](#class_routine__calibration__servos_1a9d99b76cdcb0be79e9cb3cf6d5ef1074)`()` 

Start the calibration sequence

#### `public void `[`end`](#class_routine__calibration__servos_1a89bba9aee1e86501461bf5a9c852581b)`()` 

End of the calibration sequence

#### `public void `[`calibration`](#class_routine__calibration__servos_1a002e54d6d37b1f033ac087deacdc252a)`()` 

# class `Routine_eeprom_init` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`Routine_eeprom_init`](#class_routine__eeprom__init_1a8545965ca1cab575b84c29b2d7ce6552)`()` | 
`public void `[`init`](#class_routine__eeprom__init_1a718046fad657716d7fc7365a6c5c8d0a)`(`[`Hackberry_hand`](#class_hackberry__hand)` * hand)` | 

## Members

#### `public  `[`Routine_eeprom_init`](#class_routine__eeprom__init_1a8545965ca1cab575b84c29b2d7ce6552)`()` 

#### `public void `[`init`](#class_routine__eeprom__init_1a718046fad657716d7fc7365a6c5c8d0a)`(`[`Hackberry_hand`](#class_hackberry__hand)` * hand)` 

# class `Routine_moves` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`Routine_moves`](#class_routine__moves_1a6cd75ed8097220a119b49106be3390a5)`()` | 
`public void `[`init`](#class_routine__moves_1a23e2d81e1806eb834886fe4572efc659)`(`[`Hackberry_hand`](#class_hackberry__hand)` * hand)` | 
`public void `[`execute`](#class_routine__moves_1a7293ae56b4f1c08886cddce4fc6a5380)`()` | 

## Members

#### `public  `[`Routine_moves`](#class_routine__moves_1a6cd75ed8097220a119b49106be3390a5)`()` 

#### `public void `[`init`](#class_routine__moves_1a23e2d81e1806eb834886fe4572efc659)`(`[`Hackberry_hand`](#class_hackberry__hand)` * hand)` 

#### `public void `[`execute`](#class_routine__moves_1a7293ae56b4f1c08886cddce4fc6a5380)`()` 

# class `RoutineHandler` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`Routine_bluetooth`](#class_routine__bluetooth)` `[`bluetooth`](#class_routine_handler_1a424b742f188e8f700241b2cb7be5e4c8) | 
`public `[`Routine_buttons`](#class_routine__buttons)` `[`buttons`](#class_routine_handler_1abfbca84c3c2aa59c8a0fbabcb43bf4ae) | 
`public `[`Routine_moves`](#class_routine__moves)` `[`moves`](#class_routine_handler_1ac32f7f54a667e4fb81744f0aec1763bd) | 
`public `[`Routine_battery`](#class_routine__battery)` `[`batteryMonitoring`](#class_routine_handler_1afd167f218cc108e4506e6552d6a74a23) | 
`public `[`Routine_eeprom_init`](#class_routine__eeprom__init)` `[`eeprom_init`](#class_routine_handler_1a4fe308f451b8c4b4e446b790d6c2e8cf) | 
`public `[`Routine_calibration_sensor`](#class_routine__calibration__sensor)` `[`calibration_sensor`](#class_routine_handler_1ab4f6fbed1084e3a703d9a7f5329056f5) | 
`public `[`Routine_calibration_servos`](#class_routine__calibration__servos)` `[`calibration_servos`](#class_routine_handler_1ac1ee68f8d0c4102db7b2e87145919d28) | 
`public  `[`RoutineHandler`](#class_routine_handler_1a8bdf1218e20d394f0e8de3baea9ad4ee)`()` | Constructor : instantiate all routines
`public void `[`init`](#class_routine_handler_1a3521bf21695a6efd2d91cb7cfb8d2dd0)`(`[`Hackberry_hand`](#class_hackberry__hand)` * hand)` | 

## Members

#### `public `[`Routine_bluetooth`](#class_routine__bluetooth)` `[`bluetooth`](#class_routine_handler_1a424b742f188e8f700241b2cb7be5e4c8) 

#### `public `[`Routine_buttons`](#class_routine__buttons)` `[`buttons`](#class_routine_handler_1abfbca84c3c2aa59c8a0fbabcb43bf4ae) 

#### `public `[`Routine_moves`](#class_routine__moves)` `[`moves`](#class_routine_handler_1ac32f7f54a667e4fb81744f0aec1763bd) 

#### `public `[`Routine_battery`](#class_routine__battery)` `[`batteryMonitoring`](#class_routine_handler_1afd167f218cc108e4506e6552d6a74a23) 

#### `public `[`Routine_eeprom_init`](#class_routine__eeprom__init)` `[`eeprom_init`](#class_routine_handler_1a4fe308f451b8c4b4e446b790d6c2e8cf) 

#### `public `[`Routine_calibration_sensor`](#class_routine__calibration__sensor)` `[`calibration_sensor`](#class_routine_handler_1ab4f6fbed1084e3a703d9a7f5329056f5) 

#### `public `[`Routine_calibration_servos`](#class_routine__calibration__servos)` `[`calibration_servos`](#class_routine_handler_1ac1ee68f8d0c4102db7b2e87145919d28) 

#### `public  `[`RoutineHandler`](#class_routine_handler_1a8bdf1218e20d394f0e8de3baea9ad4ee)`()` 

Constructor : instantiate all routines

#### `public void `[`init`](#class_routine_handler_1a3521bf21695a6efd2d91cb7cfb8d2dd0)`(`[`Hackberry_hand`](#class_hackberry__hand)` * hand)` 

# class `VarSpeedServo` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`VarSpeedServo`](#class_var_speed_servo_1a0793151760bf59318cd97004fb787e6a)`()` | 
`public uint8_t `[`attach`](#class_var_speed_servo_1a3c9ba262a19fdbc857f3229c1d96f76a)`(int pin)` | 
`public uint8_t `[`attach`](#class_var_speed_servo_1a6a0711f1cebcf8159a1adb9a631ee510)`(int pin,int min,int max)` | 
`public void `[`detach`](#class_var_speed_servo_1adf785fd02e3bd0267626fbf25b25c731)`()` | 
`public void `[`write`](#class_var_speed_servo_1a6e8e59da5ce0a3ccb241b700f42b828e)`(int value)` | 
`public void `[`write`](#class_var_speed_servo_1a6e065cf4ac210c418a5026b9b0bb0d8f)`(int value,uint8_t speed)` | 
`public void `[`write`](#class_var_speed_servo_1a7e23b311fbd980cf376464a5cf47b0b5)`(int value,uint8_t speed,bool wait)` | 
`public void `[`writeMicroseconds`](#class_var_speed_servo_1af4952fc761ee68a3d573b20b5d49cd07)`(int value)` | 
`public void `[`slowmove`](#class_var_speed_servo_1af3fa4981500c89ad14430360061ea0e0)`(int value,uint8_t speed)` | 
`public void `[`stop`](#class_var_speed_servo_1a8b0a297297337c7c89f8f0cbfa63c4bb)`()` | 
`public int `[`read`](#class_var_speed_servo_1ae6875fd241b46fd9a34bd9be62175a9e)`()` | 
`public int `[`readMicroseconds`](#class_var_speed_servo_1a9592484d81e2f61076562caac3ca2d98)`()` | 
`public bool `[`attached`](#class_var_speed_servo_1ace24a52c5cad9446bf3b408fc1b52860)`()` | 
`public uint8_t `[`sequencePlay`](#class_var_speed_servo_1a2ec6f4ef2e4d44c10f4a0e32876ecebc)`(`[`servoSequencePoint`](#structservo_sequence_point)` sequenceIn,uint8_t numPositions,bool loop,uint8_t startPos)` | 
`public uint8_t `[`sequencePlay`](#class_var_speed_servo_1ae43ad18ba9125ece70b89a0aab4d6d51)`(`[`servoSequencePoint`](#structservo_sequence_point)` sequenceIn,uint8_t numPositions)` | 
`public void `[`sequenceStop`](#class_var_speed_servo_1a19dc1380c34a77c033b65a8a37d92800)`()` | 
`public void `[`wait`](#class_var_speed_servo_1a9bfc60c74c626a6dfdaedc4c71b128f7)`()` | 
`public bool `[`isMoving`](#class_var_speed_servo_1ab6b35ec5cc0e661f578e5ec43c8fd313)`()` | 

## Members

#### `public  `[`VarSpeedServo`](#class_var_speed_servo_1a0793151760bf59318cd97004fb787e6a)`()` 

#### `public uint8_t `[`attach`](#class_var_speed_servo_1a3c9ba262a19fdbc857f3229c1d96f76a)`(int pin)` 

#### `public uint8_t `[`attach`](#class_var_speed_servo_1a6a0711f1cebcf8159a1adb9a631ee510)`(int pin,int min,int max)` 

#### `public void `[`detach`](#class_var_speed_servo_1adf785fd02e3bd0267626fbf25b25c731)`()` 

#### `public void `[`write`](#class_var_speed_servo_1a6e8e59da5ce0a3ccb241b700f42b828e)`(int value)` 

#### `public void `[`write`](#class_var_speed_servo_1a6e065cf4ac210c418a5026b9b0bb0d8f)`(int value,uint8_t speed)` 

#### `public void `[`write`](#class_var_speed_servo_1a7e23b311fbd980cf376464a5cf47b0b5)`(int value,uint8_t speed,bool wait)` 

#### `public void `[`writeMicroseconds`](#class_var_speed_servo_1af4952fc761ee68a3d573b20b5d49cd07)`(int value)` 

#### `public void `[`slowmove`](#class_var_speed_servo_1af3fa4981500c89ad14430360061ea0e0)`(int value,uint8_t speed)` 

#### `public void `[`stop`](#class_var_speed_servo_1a8b0a297297337c7c89f8f0cbfa63c4bb)`()` 

#### `public int `[`read`](#class_var_speed_servo_1ae6875fd241b46fd9a34bd9be62175a9e)`()` 

#### `public int `[`readMicroseconds`](#class_var_speed_servo_1a9592484d81e2f61076562caac3ca2d98)`()` 

#### `public bool `[`attached`](#class_var_speed_servo_1ace24a52c5cad9446bf3b408fc1b52860)`()` 

#### `public uint8_t `[`sequencePlay`](#class_var_speed_servo_1a2ec6f4ef2e4d44c10f4a0e32876ecebc)`(`[`servoSequencePoint`](#structservo_sequence_point)` sequenceIn,uint8_t numPositions,bool loop,uint8_t startPos)` 

#### `public uint8_t `[`sequencePlay`](#class_var_speed_servo_1ae43ad18ba9125ece70b89a0aab4d6d51)`(`[`servoSequencePoint`](#structservo_sequence_point)` sequenceIn,uint8_t numPositions)` 

#### `public void `[`sequenceStop`](#class_var_speed_servo_1a19dc1380c34a77c033b65a8a37d92800)`()` 

#### `public void `[`wait`](#class_var_speed_servo_1a9bfc60c74c626a6dfdaedc4c71b128f7)`()` 

#### `public bool `[`isMoving`](#class_var_speed_servo_1ab6b35ec5cc0e661f578e5ec43c8fd313)`()` 

# struct `Mapping_Struct` 

Structure representing the EEPROM memory of the [Hackberry](#class_hackberry) board. The order of the variables is important here: it determines their place in the EEPROM memory.

Example: magicWord is located first in the structure, so it will be set to the very first address of the EEPROM (0x0000)

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public unsigned long `[`magicWord`](#struct_mapping___struct_1aab36a49aadb46f14a85b49f83466ab89) | 
`public char `[`selectedHand`](#struct_mapping___struct_1a071eee61b0e09728fa2e5e9f2708bbc1) | 
`public unsigned char `[`servoSpeed`](#struct_mapping___struct_1a9c39ff766964d6c1706e135ff0ee87ef) | 
`public unsigned char `[`thumbMin`](#struct_mapping___struct_1a50d55a177496522857af35f70a365186) | 
`public unsigned char `[`thumbMax`](#struct_mapping___struct_1ab2a5bd108ce53303bf21e95001fdc537) | 
`public unsigned char `[`indexMin`](#struct_mapping___struct_1acd019a1ce244904a525f15e6c32b0c26) | 
`public unsigned char `[`indexMax`](#struct_mapping___struct_1aaa05b13f20dcce4b22eadf02a6c472bb) | 
`public unsigned char `[`fingersMin`](#struct_mapping___struct_1a39da8c22885a5a8b2065d20fc155f24d) | 
`public unsigned char `[`fingersMax`](#struct_mapping___struct_1ab50a465e3c05e2b564b5c44671dfffba) | 
`public unsigned char `[`sensorType`](#struct_mapping___struct_1a007c764dfd7e083ab3d663890f8b0b44) | 
`public int `[`sensorMin`](#struct_mapping___struct_1ac39ec91575c7a8d2e23e9d3e647818e6) | 
`public int `[`sensorMax`](#struct_mapping___struct_1af00755bddf85a75e5c88b8da19c99f33) | 

## Members

#### `public unsigned long `[`magicWord`](#struct_mapping___struct_1aab36a49aadb46f14a85b49f83466ab89) 

#### `public char `[`selectedHand`](#struct_mapping___struct_1a071eee61b0e09728fa2e5e9f2708bbc1) 

#### `public unsigned char `[`servoSpeed`](#struct_mapping___struct_1a9c39ff766964d6c1706e135ff0ee87ef) 

#### `public unsigned char `[`thumbMin`](#struct_mapping___struct_1a50d55a177496522857af35f70a365186) 

#### `public unsigned char `[`thumbMax`](#struct_mapping___struct_1ab2a5bd108ce53303bf21e95001fdc537) 

#### `public unsigned char `[`indexMin`](#struct_mapping___struct_1acd019a1ce244904a525f15e6c32b0c26) 

#### `public unsigned char `[`indexMax`](#struct_mapping___struct_1aaa05b13f20dcce4b22eadf02a6c472bb) 

#### `public unsigned char `[`fingersMin`](#struct_mapping___struct_1a39da8c22885a5a8b2065d20fc155f24d) 

#### `public unsigned char `[`fingersMax`](#struct_mapping___struct_1ab50a465e3c05e2b564b5c44671dfffba) 

#### `public unsigned char `[`sensorType`](#struct_mapping___struct_1a007c764dfd7e083ab3d663890f8b0b44) 

#### `public int `[`sensorMin`](#struct_mapping___struct_1ac39ec91575c7a8d2e23e9d3e647818e6) 

#### `public int `[`sensorMax`](#struct_mapping___struct_1af00755bddf85a75e5c88b8da19c99f33) 

# struct `servo_t` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`ServoPin_t`](#struct_servo_pin__t)` `[`Pin`](#structservo__t_1a04bcc6cf13ea5cd2c4dabdc977e054cb) | 
`public unsigned int `[`ticks`](#structservo__t_1ad1d758a6f4b18bf2eee4d48d1bf9fad6) | 
`public unsigned int `[`value`](#structservo__t_1adc2b5c83db25e2965b7464158ad4f83a) | 
`public unsigned int `[`target`](#structservo__t_1af0128eb1e193a92a7895f8fe4ea31b1b) | 
`public uint8_t `[`speed`](#structservo__t_1ae5dc6c8f716aa648cdb29d493c434c0b) | 

## Members

#### `public `[`ServoPin_t`](#struct_servo_pin__t)` `[`Pin`](#structservo__t_1a04bcc6cf13ea5cd2c4dabdc977e054cb) 

#### `public unsigned int `[`ticks`](#structservo__t_1ad1d758a6f4b18bf2eee4d48d1bf9fad6) 

#### `public unsigned int `[`value`](#structservo__t_1adc2b5c83db25e2965b7464158ad4f83a) 

#### `public unsigned int `[`target`](#structservo__t_1af0128eb1e193a92a7895f8fe4ea31b1b) 

#### `public uint8_t `[`speed`](#structservo__t_1ae5dc6c8f716aa648cdb29d493c434c0b) 

# struct `ServoPin_t` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public uint8_t `[`nbr`](#struct_servo_pin__t_1ad2ff0e34820e04a276e38d359021b03c) | 
`public uint8_t `[`isActive`](#struct_servo_pin__t_1aaf3c1889bb99bc6f936a3cfb6eba532a) | 

## Members

#### `public uint8_t `[`nbr`](#struct_servo_pin__t_1ad2ff0e34820e04a276e38d359021b03c) 

#### `public uint8_t `[`isActive`](#struct_servo_pin__t_1aaf3c1889bb99bc6f936a3cfb6eba532a) 

# struct `servoSequencePoint` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public uint8_t `[`position`](#structservo_sequence_point_1ae73a475725ceb0b145531a16cb1132c8) | 
`public uint8_t `[`speed`](#structservo_sequence_point_1a19b3e149684ef1f71a1c819b7cbfccb3) | 

## Members

#### `public uint8_t `[`position`](#structservo_sequence_point_1ae73a475725ceb0b145531a16cb1132c8) 

#### `public uint8_t `[`speed`](#structservo_sequence_point_1a19b3e149684ef1f71a1c819b7cbfccb3) 

Generated by [Moxygen](https://sourcey.com/moxygen)