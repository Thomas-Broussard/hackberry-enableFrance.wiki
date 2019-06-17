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
