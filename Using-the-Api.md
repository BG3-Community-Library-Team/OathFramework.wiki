Once your Custom Paladin Subclass has been registered, all that's left is listening for events that should cause an Oath to Break or Redeem, and then calling the Modify Oath API function.

You'll need to utilize Script Extender to create Osiris Listeners, watching for events that you will then provide logic to in order to determine if the conditions are met or not. Once the conditions are met, you need a few things things: any IDs for required mods, the relevant Character's ID the relevant Subclass Tag, and whether you want it to be a `Break` or `Redeem` event. Pass those in to `Mods.OF.API.ModifyOath()` like so:

```lua
Mods.OF.Api.ModifyOath({
  modGuids = { "UUID of required mod", "Possible UUID of additional mod" },
  CharacterId = "UUID of character completing the event",
  SubclassTagId = "Name_UUID of Subclass Tag (ex. PALADIN_ANCIENTS_7c89622b-4194-41df-b2ff-145a5056ee49)"
  EventType = "Break or Redeem"
})
```

An example of this in practice might look like this:

```lua
ModuleUUID = "7c89622b-4194-41df-b2ff-145a5056ee49"

Ext.Osiris.RegisterListener("FlagSet", 2, "after", function (flag, _, dialogInstance) 
  if flag == "HAG_Hag_State_HagGivenMercy_a3c0a36a-ccce-4f35-7b54-9ab22d6ac534" then
    for _, character in pairs(Osi.DB_DialogPlayers:Get(dialogInstance, _) do
      if IsTagged(character[1], "PALADIN_DEVOTION_2de0a4fc-5831-4439-94d3-a7ff9b7aacf6", 0) and 
         IsTagged(character[1], "PALADIN_6d85ab2d-5c23-498c-a61e-98f05a00177a", 1) then
        Mods.OF.Api.ModifyOath({
          modGuids = "f633f957-e650-490d-aa20-62fa8db33db6",
          CharacterId = character[1],
          SubclassTagId = "PALADIN_DEVOTION_2de0a4fc-5831-4439-94d3-a7ff9b7aacf6",
          EventType = "Break"})
      end
    end
  end
end)
```