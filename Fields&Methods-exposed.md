# Fields and Methods exposed

There are a few fields exposed to your Script. 

- `this` is your Script. 
- `gameObject` is the GameObject your Script is attached to.
- `transform` is the `Transform` of the GameObject your Script is attached to. 
- `enabled` determines whether your Script, or the GameObject, is enabled/active.

You can use *all* methods these fields expose, so for example, say `gameObject.GetComponent(myScript)` to get your Script. This would also be represented with `this`^^

The array of things exposed to your Script will grow as I update this mod, so watch the Changelog for new things to do.