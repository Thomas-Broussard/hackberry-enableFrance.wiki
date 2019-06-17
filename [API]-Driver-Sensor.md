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
