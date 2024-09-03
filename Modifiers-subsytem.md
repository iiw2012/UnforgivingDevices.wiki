## Description

Modifiers are scripts bound to the device that perceive various events around it and generate responses. For example, a modifier adds gold to the inventory when the player removes the device.
Modifiers have certain properties and restrictions that they obey:
 - Each device can have no more than one modifier of each type.
 - Modifiers can be set in the armor script in esp, and/or added by the patcher when the device first appears in the inventory.
 - Modifier settings are set during its generation and are not changed afterwards.
 - Modifier settings of the same type are stored individually for each device.
 - Modifiers are processed only on equipped devices. And some events handled only for the player.

### Implementation

The modifier subsystem consists of several parts:
 - Modifier Manager - coordinates the whole system, collects and passes events to modifiers.
 - Modifiers Storages - self-registering containers of created modifiers.
 - Configuration - each device has properties for storing configurations of applied modifiers.
 - Patcher - Patcher can also be used to distribute modifiers on devices, so it can be referred to this subsystem, although it is not a mandatory part of it.
 - There are also separate quests, scripts and methods that are scattered throughout the framework and help to collect events for the manager.

#### Modifier Manager
```papyrus
Scriptname UD_ModifierManager_Script extends Quest
```
#### Modifiers Storages

```papyrus
ScriptName UD_ModifierStorage extends Quest
```
To make Modifiers Storage all you need to do is create a quest, bind the ```UD_ModifierStorage``` script to it, and add modifiers aliases. See ```UD_ModifierSlots_Quest``` Quest for the reference.
#### Base modifier script

```papyrus
Scriptname UD_Modifier extends ReferenceAlias
```

#### Configuration data 
```papyrus
Scriptname UD_CustomDevice_RenderScript extends ObjectReference  

; <...>

Alias[]     Property UD_ModifiersRef          auto
String[]    Property UD_ModifiersDataStr      auto
Form[]      Property UD_ModifiersDataForm1    auto
Form[]      Property UD_ModifiersDataForm2    auto
Form[]      Property UD_ModifiersDataForm3    auto
Form[]      Property UD_ModifiersDataForm4    auto
Form[]      Property UD_ModifiersDataForm5    auto
```

#### Event processing

Modifier

#### Modifier processor list
```papyrus
Function GameLoaded()
Function TimeUpdateSecond(Float afTime)
Function TimeUpdateHour(Float afMult)
Function Orgasm()
Function DeviceLocked()
Function DeviceUnlocked()
Function MinigameStarted(UD_CustomDevice_RenderScript akMinigameDevice)
Function MinigameEnded(UD_CustomDevice_RenderScript akMinigameDevice)
Function WeaponHit(Weapon akWeapon, Float afDamage)
Function SpellHit(Form akSpell, Float afDamage)
Function SpellCast(Spell akSpell)
Function ConditionLoss(Int aiCondition)
Function StatEvent(String asStatName, Int aiStatValue)
Function Sleep(Float afDuration, Bool abInterrupted)
Function ActorAction(Int aiActorAction, Form akSource)
Function KillMonitor(ObjectReference akVictim, Int aiCrimeStatus)
```

## Custom modifiers

Custom modifier or modifier in general - a type of modifier that is created as a standalone script with a complete logic of reaction to external events. It, like any modifier, can have flexible customization, but, in general, acts according to the same template. On the other hand, this pattern of actions can be very complex, as the script can take into account all possible events, and the outcome is limited only by the developer's imagination.

### List of (custom) modifiers

#### UD_Modifier_Armor

**Name:** Armor<br/>
**Alias:** ARM<br/>
**Description:** When equipping a device, adds keywords of the specified armor type and material to the base form, as well as sets the armor rating.
| Parameter  | Type    | Default Value | Description |
|------------|---------|---------------|-------------|
| DataStr[0] | String  | Light         | Armor type (Light or Heavy)  |
| DataStr[1] | String  | Leather       | Armor material (Ebony, Leather, Iron, Steel etc)  |
| DataStr[2] | Int     | 0             | Armor value |

#### UD_Modifier_Armor (alternative decoration)

```
NameFull:   Armor
NameAlias:  ARM

When equipping a device, adds keywords of the specified armor type and material to the base form and sets the armor rating.

Parameters:
    [0]     String      Armor type: Light, Heavy.
        
    [1]     String      Armor material like in keyword ArmorMaterial*** (see FormList MaterialsArmor)
        
    [2]     Int         Armor value
```
#### UD_Modifier_BoundWeapon
```
NameFull:   Bound Weapon
NameAlias:  BWE

When actor unsheathes a weapon, the specified form is summoned instead

Parameters:

Form arguments:
    Form1   Weapon/Spell/FormList   Bound Weapon or Spell to force equip (or FormList with possible spells/weapons)
     
    Form2   Spell                   (optional) Spell that summons bound weapon specified in Form1
```

#### UD_Modifier_CheapLocks
```
NameFull:   Cheap Locks
NameAlias:  CLO

Devices locks can get randomely jammed over time or when wearer is attacked

Parameters:
    [0]     Float   (optional) Chance to get jammed lock every hour
                    Default value: 0.0 % per hour

    [1]     Float   (optional) Chance to get jammed lock when hit with a weapon
                    Default value: 0.0 % per hit
                        
    [2]     Float   (optional) Chance that the lock will jam, proportional to the damage taken
                    Default value: 0.0 % per damage point
```
#### UD_Modifier_Demanding
```
NameFull:   Demanding
NameAlias:  DEM

Wearer have to pay for every escape attempt

Parameters:
    [0]     Int     (optional) Minimum value of coefficient A (absolute value)
                    Default value: 0
                        
    [1]     Int     (optional) Maximum value of coefficient A (absolute value)
                    Default value: Parameter [0]
                        
    [2]     Int     (optional) Minimum value of coefficient B (proportional to device level)
                    Default value: 0
                        
    [3]     Int     (optional) Maximum value of coefficient B (proportional to device level)
                    Default value: Parameter [2]
    
Example:
    GoldVaue = A + B * <level>
    where A and B are in ranges defined by parameters above
```
#### UD_Modifier_Destroy
```
NameFull:   Destroy
NameAlias:  DOR

This device will be destroyed on removal

Parameters:
    None
```
#### UD_Modifier_Evolve
```
NameFull:   Evolve
NameAlias:  EVL

Device will evolve after certain condition is fullfiled

Parameters:
    [0]     Int     (optional) Type of monitored value
                        0 - Hours
                        1 - Orgasms
                       -1 - Device have already evolved
                    Default value: 0 (Hours)
                    
    [1]     Variant (optional) Amount of value required to evolve
                        Hours -> Float
                        Orgasms -> Int
                    Default value: 6.0

Form arguments:
    Form1           Device in to which will current device evolve. In case this is formlist, random device from formlist will be used.
    Form2           Device in to which will current device evolve. In case this is formlist, random device from formlist will be used.
    Form3           Device in to which will current device evolve. In case this is formlist, random device from formlist will be used.
    Form4           Device in to which will current device evolve. In case this is formlist, random device from formlist will be used.
    Form5           Device in to which will current device evolve. In case this is formlist, random device from formlist will be used.
    In case more then one FormX is filled, random one will be choosen

Example:
    0,24.5  = Evolves after 1 day and half a hour
    1,3     = Evolves after 3 actor orgasms
```

#### UD_Modifier_Heal
```
NameFull:   Mass regeneration
NameAlias:  MRG

This device restores the durability of all equipment over time

Parameters:
    [0]     Float   Regeneration ability per game day
```
#### UD_Modifier_HMA
```
NameFull:   Hour Manifest
NameAlias:  HMA

There is chance that wearer will be every hour locked in new manifested device

Parameters:
    [0]     Int     Chance to summon and lock random device (see UDCustomDeviceMain::ManifestDevices) on the wearer every hour.
                        
    [1]     Int     (optional) Number of devices to summon
                    Default value: 1
```

#### UD_Modifier_Loose
```
NameFull:   Loose
NameAlias:  LOS

Device is loose, allowing to wearer to struggle from it even when they have tied hands

Parameters:
    [0]     Float   (optional) The accessibility of the device (0.0 - 1.0). Used to check accessibility in 
                    UD_CustomDevice_RenderScript::getAccesibility
                    Default value: 0.0
```

#### UD_Modifier_LootGold
```
NameFull: Gold loot
NameAlias: LG

Escaping device will reward actor with gold

Parameters:
    [0]     Int     (optional) Minimum value of coefficient A (absolute value)
                    Default value: 0
                    
    [1]     Int     (optional) Maximum value of coefficient A (absolute value)
                    Default value: Parameter [0]
                        
    [2]     Int     (optional) Minimum value of coefficient B (proportional to level)
                    Default value: 0
                        
    [3]     Int     (optional) Maximum value of coefficient B (proportional to level)
                    Default value: Parameter [2]
    
Example:
    GoldVaue = A + B * <level>
    where A and B are in ranges defined by parameters above
    100             = Actor will get 100 gold
    100,500         = Actor will get gold in range (100; 500)
    100,500,10,50   = Actor with lvl 10 will get gold in range (100; 500) + 10 * (10; 50) or (200; 1000)
    100,500,10      = Actor with lvl 5 will get gold in range (100; 500) + 5 * (10; 10) or (150; 550)
```

#### UD_Modifier_LootItem
```
NameFull:   Loot Item
NameAlias:  LI

Upon release from the device, the actor will receive items as a reward

Parameters:
    [0]     Int     (optional) Number of items from Form1 to award
                    Default value: 1
                    
    [1]     Int     (optional) Number of items from Form2 to award
                    Default value: 1
                        
    [2]     Int     (optional) Number of items from Form3 to award
                    Default value: 1
                    
    [3]     Int     (optional) Number of items from Form4 to award
                    Default value: 1

Form arguments:
    Form1           Item the actor will receive
    Form2           Item the actor will receive
    Form3           Item the actor will receive
    Form4           Item the actor will receive
        
Example:
    1               Reward actor with 1x Form1,Form2,Form3 (if filled)
    1,2,3           Reward actor with 1x Form1, 2x Form2, 3x Form3 (if filled)
```

#### UD_Modifier_Midas
```
NameFull:   Midas
NameAlias:  MDS

This device generates a small amount of gold every hour

Parameters:
    [0]     Int     (optional) Minimum value of coefficient A (absolute value)
                    Default value: 0
                        
    [1]     Int     (optional) Maximum value of coefficient A (absolute value)
                    Default value: Parameter [0]
                        
    [2]     Int     (optional) Minimum value of coefficient B (proportional to level)
                    Default value: 0
                        
    [3]     Int     (optional) Maximum value of coefficient B (proportional to level)
                    Default value: Parameter [2]
    
Example:
    GoldVaue = A + B * <level>
    where A and B are in ranges defined by parameters above
```
#### UD_Modifier_OMA
```
NameFull:   Orgasm Manifest
NameAlias:  OMA

Everytime wearer orgasms, there is chance that device will manifest

Parameters:
    [0]     Int     Chance to summon and lock random device (see UDCustomDeviceMain::ManifestDevices) on the wearer after orgasm.
                    
    [1]     Int     (optional) Number of devices to summon
                    Default value: 1
```

#### UD_Modifier_Regen
```
NameFull:   Regeneration
NameAlias:  REG

Device will slowly repair itself

Parameters:
    [0]     Float   Regeneration ability per game day
```

#### UD_Modifier_Sentient
```
NameFull:   Sentient
NameAlias:  SNT

Device is sentient, and can activate other devices when in danger

Parameters:
    [0]     Int     How sentient is this device (0 - 100)
                    Default value: 0
```
## Combo modifiers

Combo modifiers (CMs) are a subclass of modifiers that consist of a trigger script (hereafter just Trigger) and an outcome script (hereafter just Outcome) that are selected from predefined lists and can be used in any combination. CM forwards incoming events to the Trigger, and when it responds (returns true), the Outcome procedure is executed.

Base class for the CM is implemented in the file:
```papyrus
ScriptName UD_Modifier_Combo extends UD_Modifier
```
Like any other modifier CM uses the configuration stored in the device properties, but with certain caveats:
- The arguments in `DataStr` are shared between the Trigger and the Outcome. Indexes 0..6 are used in the Trigger, and all subsequent indexes are used in the Outcome. It is potentially possible to pass information between the Trigger and the Outcome using these arguments, but this is not used anywhere right now.
- `DataForm1` - stores the trigger script.
- `DataForm2` - stores the outcome script.
- `DataForm3` - passed to the Trigger.
- `DataForm4` - passed to the Outcome.
- `DataForm5` - passed to the Outcome.

As an example, consider the following configuration of property values on a device. 
```papyrus
UD_ModifiersRef[0]        = <UD_Modifier_Combo>             ; alias with generic combo modifier script on it 
UD_ModifiersDataStr[0]    = "DU,50.0,,,,,,1,3,0"            ; 0..6 arguments for the Trigger, all of the following arguments for the Outcome
UD_ModifiersDataForm1[0]  = <UD_ModTrigger_DeviceEvent>     ; MiscForm with attached trigger script
UD_ModifiersDataForm2[0]  = <UD_ModOutcome_AddItem>         ; MiscForm with attached outcome script
UD_ModifiersDataForm3[0]  = None                            ; is passed to the Trigger
UD_ModifiersDataForm4[0]  = <Lockpick>                      ; is passed to the Outcome
UD_ModifiersDataForm5[0]  = None                            ; is passed to the Outcome
```
The `UD_ModTrigger_DeviceEvent` trigger reacts to manipulation of its own device and the first 7 arguments from the `DataStr` (`DU,50.0,,,,,`) along with `DataForm3` are passed to it. This causes the trigger to activate on the `DeviceUnlock` event with a 50% probability. The procedure from the outcome script will then be called with the remaining arguments from DataStr (`1,3,0`) and `DataForm4`, `DataForm5`. The given values for the Outcome will have the following effect: 1-3 lockpicks will be added to the player's inventory.

The example above showed one way in which CM can be used. When a template combo-modifier is added to the device, and then filled with the desired trigger, outcome and configuration for them. There are several such templates made for this use case, which lie in the `UD_ModifierSlotsCMB_Quest` storage. `CMN1 .. CMN5` for the modifiers with the negative effects and `CMP1 .. CMP5` for the modifiers with the positive effects.

### Triggers

The trigger accepts incoming event information from the modification manager and returns either true or false. It can also write some information into DataStr parameters to implement “memory-aware” algorithms. It essentially repeats the work of a regular modifier, but with limited capabilities and with one type of reaction: true/false.

#### Implementation
Base class for the Trigger is implemented in the file:
```papyrus
Scriptname UD_ModTrigger extends MiscObject
```
It extends MiscObject so every Trigger should be placed on unique MiscObject in esp.

### Outcomes

The Outcome of a combo modifier is essentially a simple procedure that performs one simple action according to the passed configuration.

#### Implementation
Base class for the Outcome is implemented in the file:
```papyrus
Scriptname UD_ModOutcome extends MiscObject
```
It extends MiscObject so every Outcome should be placed on unique MiscObject in esp.

### Generic Combo Modifiers



### Presets for combo modifiers

## Patcher and modifiers

### Presets for patcher