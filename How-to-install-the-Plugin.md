## Basic instructions

This plugin installs just like any other basic plugin, however you do need Citizens2 from [here](https://www.spigotmc.org/resources/citizens.13811/)
Yes, that is a premium link, consider buying it :) You can get it for free from theyre build site [here](https://ci.citizensnpcs.co/job/Citizens2/) though!

Once you have Citizens2 installed, simply install it just like you did with Citizens2 and your done!

## Some notes

You may get some errors from the default configs because:

* You may not have a NPC with an id of 0
* You may not have mmo items or custom items installed (Thats okay, theyre not required!)
* You may not have the mmo items or custom items ID's in the default config

If any of these apply to you, just set `traders` field to this:

```json
{
  "traders": []
}
```

From there, you can create your own configurations, and not worry about the default configuration, the default configuration only serves to show a base example.