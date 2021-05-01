# Base/Core/Common plugin

```
J-Base.js
```

[Direct link to the code](https://github.com/je-can-code/rmmz/blob/master/test-bed/js/plugins/J-Base.js)

## Non-Developer Overview
This plugin is the base/core/common plugin leveraged by just about every single plugin I've written. This means that it is not only _required_, but likely needs to come before every other plugin written by me.

## Developer Overview
The `J-Base` plugin is where all the common classes and note-reading takes place. Numerous plugins I've written look for custom tags in the notes on the various elements of the database, such as skills or weapons. Additionally, if a class needed to be accessed and translated in the plugin parameters (like the recipes of `JAFTING`), then it is also stored here.

Other common resources, such as the names of parameters for access via `TextManager` (for sp/ex params) live here as well.