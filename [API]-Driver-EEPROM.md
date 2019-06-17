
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
