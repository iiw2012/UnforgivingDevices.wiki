## Description

Modifiers are scripts bound to the device that perceive various events around it and generate responses. For example, a modifier adds gold to the inventory when the player removes the device.
Modifiers have certain properties and restrictions that they obey:
 - Each device can have no more than one modifier of each type.
 - Modifiers can be set in the armor script in esp, and/or added by the patcher when the device first appears in the inventory.
 - Modifier settings are set during its generation and are not changed afterwards.
 - Modifier settings of the same type are stored individually for each device.

### Implementation

#### Modifiers Storages


#### Base script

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

## Custom modifiers

### List of custom modifiers

## Combo modifiers

### Triggers

### Outcomes

### Presets for combo modifiers

## Patcher and modifiers

### Presets for patcher