## Description

Modifiers are scripts bound to the device that perceive various events around it and generate responses. For example, a modifier adds gold to the inventory when the player removes the device.
Modifiers have certain properties and restrictions that they obey:
 - Each device can have no more than one modifier of each type.
 - Modifiers can be set in the armor script in esp, and/or added by the patcher when the device first appears in the inventory.
 - Modifier settings are set during its generation and are not changed afterwards.
 - Modifier settings of the same type are stored individually for each device.
 - Modifiers are processed only on equipped devices. And some events handled only for the player.

### Implementation

#### Modifiers Storages

```papyrus
ScriptName UD_ModifierStorage extends Quest
```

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
                        Default value: Leather
        
    [2]     Int         Armor value
                        Default value: 0
```

## Combo modifiers

Combo modifiers (CMs) are a subclass of modifiers that consist of a trigger script (hereafter just Trigger) and an outcome script (hereafter just Outcome) that are selected from predefined lists and can be used in any combination. CM forwards incoming events to the Trigger, and when it responds (returns true), the Outcome procedure is executed.

Base class for the CM is implemented in the file:
```papyrus
ScriptName UD_Modifier_Combo extends UD_Modifier
```
Like any other modifier CM uses the configuration stored in the device properties, but with certain caveats:
- The arguments in DataStr are shared between the Trigger and the Outcome. Indexes 0..6 are used in the Trigger, and all subsequent indexes are used in the Outcome. It is potentially possible to pass information between the Trigger and the Outcome using these arguments, but this is not used anywhere right now.
- DataForm1 - stores the trigger script.
- DataForm2 - stores the outcome script.
- DataForm3 and DataForm4 are passed to the Outcome.

As an example, consider the following configuration of property values on a device. 
```papyrus
UD_ModifiersRef[0]        = <UD_Modifier_Combo>
UD_ModifiersDataStr[0]    = "DU,50.0,,,,,,1,3,0"
UD_ModifiersDataForm1[0]  = <UD_ModTrigger_DeviceEvent>
UD_ModifiersDataForm2[0]  = <UD_ModOutcome_AddItem>
UD_ModifiersDataForm3[0]  = <Lockpick>
UD_ModifiersDataForm4[0]  = None
```
The UD_ModTrigger_DeviceEvent trigger reacts to manipulation of its own device and the first 7 arguments from the DataStr (`DU,50.0.0,,,,,`) are passed to it. This causes the trigger to activate on the DeviceUnlock event with a 50% probability. The procedure from the outcome script will then be called with the remaining arguments from DataStr (`1,3,0`) and DataForm3, DataForm4. The given values for the Outcome will have the following effect: 1-3 lockpicks will be added to the player's inventory.

### Triggers

#### Implementation
Base class for the Trigger is implemented in the file:
```papyrus
Scriptname UD_ModTrigger extends MiscObject
```
It extends MiscObject so every Trigger should be placed on unique MiscObject in esp.

### Outcomes

#### Implementation
Base class for the Outcome is implemented in the file:
```papyrus
Scriptname UD_ModOutcome extends MiscObject
```
It extends MiscObject so every Outcome should be placed on unique MiscObject in esp.

### Presets for combo modifiers

## Patcher and modifiers

### Presets for patcher