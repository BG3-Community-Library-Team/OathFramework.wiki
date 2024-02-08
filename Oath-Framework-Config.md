## Configuration
If you're adding new Paladin Oaths, you'll need to supply an `OathFrameworkConfig.json` file. This file is what allows Oath Framework to register Subclasses for the game to properly identify when breaking or redeeming an Oath. A [Sample Config](https://github.com/BG3-Community-Library-Team/OathFramework/blob/main/OathFrameworkConfig.sample.json) is provided in the repo.

Your file will look something like this:
```json
{
  "FileVersion": 1,
  "Tags": [
    {
      "OathbreakerSubclassData": [
        {
          "SubclassTag": "PALADIN_SUBCLASS_tag-uuid-value",
          "OathbreakerTag": "OATHBREAKER_SUBCLASS_tag-uuid-value",
          "SubclassOathBrokenEventFlag": "FLAG_NAME_VALUE_flag-uuid-value",
          "CrimesToReact": ["Crime", "Another Crime", "Even more Crime"]
        }
      ]
    }
  ]
}
```

The SubclassTag and OathbreakerTag will typically be required, as will the Subclass Oath Broken Event Flag, when dealing with custom Oaths. CrimesToReact is entirely optional, but may be useful if you want certain crimes to be more likely to break a specific Oath.

Valid Crimes are:

| Crime  | Linked Crimes|
| ------------- | ------------- |
| `Assault`  | `Assault_WithInvestigation`, `Assault_Beast_LowPrio`, `Assault_Beast_HighPrio`, `IncapacitatedAssault`, `IncapacitatedAssault_WithInvestigation`, `Assault_Maddened`, `Maddened_SelfReactOnEnd`, `Assault_Banishment` |
| `AssaultRelated` | `Assault_Silenced`, `Assault_Monster_Silenced`, `Assault_FindSourceInvestigators`, `Assault_FindSourceInvestigators_Beast`, `Assault_FindSourceInvestigators_Monster`, `Assault_SourceInvestigation_Discovered`, `Assault_SourceInvestigation_Discovered_Beast`, `Assault_SourceInvestigation_Discovered_Monster`, `Assault_SourceInvestigation_NotDiscovered_WithCrimeScene`, `Assault_SourceInvestigation_NotDiscovered`, `Assault_SourceInvestigation_NotDiscovered_Beast_WithCrimeScene`, `Assault_SourceInvestigation_NotDiscovered_Beast`, `Assault_SourceInvestigation_NotDiscovered_Monster_WithCrimeScene`, `Assault_SourceInvestigation_NotDiscovered_Monster`  | 
| `Assault_Zero_Damage` | |
| `Murder`  | `Murder_WithInvestigation`, `SneakMurder`, `SneakMurder_WithInvestigation`, `Murder_Beast_LowPrio`, `Murder_Beast_HighPrio`, `SneakMurder_Beast_LowPrio`, `SneakMurder_Beast_HighPrio`, `Murder_Monster`, `SneakMurder_Monster`, `Murder_Beast_HighPrio_WithInvestigation`, `SneakMurder_Beast_HighPrio_WithInvestigation` |
| `UseForbiddenItem` | `SneakUseForbiddenItem` |
| `MoveForbiddenItem` | |
| `Vandalise` | `VandaliseNoOwner`, `ItemDestroy` |
| `PickUpEvidence` | `PickupEvidence_Unnoticed` |
| `LootOwnedCorpse` | `SneakLootOwnedCorpse` |
| `MoveOwnedCorpse` | `SneakMoveOwnedCorpse` |
| `DroppedOwnedCorpse` | `SneakDroppedOwnedCorpse`, `DroppedOwnedCorpse_WithInvestigation`, `SneakDroppedOwnedCorpse_WithInvestigation` |
| `PickUpOwnedCorpse` | `SneakPickUpOwnedCorpse` |
| `Polymorphed` | `Polymorphed_SelfReactOnEnd` |
| `Charmed` | `Charmed_SelfReactOnEnd` |
| `Lockpicking` | `SneakLockpicking` |
| `DisarmingTrap` |`SneakDisarmingTrap` |
| `Steal` | `LootOwnedCorpse`, `SneakLootOwnedCorpse`, `EmptyPocketNoticed`, `EmptyPocketNoticedInvestigation`, `Steal_NoCrimescene`, `DEN_GroveConflict_IdolStolen` |
| `Dominated` | `Dominated_SelfReactOnEnd` |
| `KnockSpell` | |
| `SpellTrapDiscovered` | |
| `PickPocketFailed` | |
| `PickPocket` | |
| `Trespassing` | |

Example:
```json
{
  "FileVersion": 1,
  "Tags": [
    {
      "modGuids": [""],
      "OathbreakerSubclassData": [
        {
          "SubclassTag": "PALADIN_ANCIENTS_7c89622b-4194-41df-b2ff-145a5056ee49",
          "OathbreakerTag": "OATHBREAKER_ANCIENTS_d84a8a0b-b648-464c-9bd5-1ed9b965da2a",
          "SubclassOathBrokenEventFlag": "GLO_PaladinOathbreaker_Event_AncientsBrokeOath_7cf0bd9c-f089-45a3-88fb-03087d3d8b95",
          "CrimesToReact": ["Assault", "UseForbiddenItem", "Vandalise"]
        }
      ]
    }
  ]
}
```