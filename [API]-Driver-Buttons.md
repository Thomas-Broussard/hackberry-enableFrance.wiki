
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

