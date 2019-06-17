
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
