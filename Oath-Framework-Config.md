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
          "SubclassOathBrokenEventFlag": "FLAG_NAME_VALUE_flag-uuid-value"
        }
      ]
    }
  ]
}
```

Example:
```json
{
  "FileVersion": 1,
  "Tags": [
    {
      "OathbreakerSubclassData": [
        {
          "SubclassTag": "PALADIN_WATCHERS_bb55a02e-bc43-4229-abe1-7d3d20093225",
          "OathbreakerTag": "OATHBREAKER_WATCHERS_4e92ba51-82fa-4bbb-b34e-da5e68f3040d",
          "SubclassOathBrokenEventFlag": "GLO_PaladinOathbreaker_Event_WatchersBrokeOath_c6bb3fca-aa4d-441c-95e5-3eb18b825c55"
        }
      ]
    }
  ]
}
```