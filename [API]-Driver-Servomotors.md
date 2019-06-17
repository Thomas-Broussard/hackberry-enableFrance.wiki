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
