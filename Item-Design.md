For context, first see the sections "ProcGun" and "ProcArmor" in [[Old Game Design Notes]]

Further implementation specific notes from `item.lobster`:

Notes on attribute design:
* An attribute must be defined such that a higher integer (between min and max) means a more desirable
  property, e.g. instead of talking about gun "Spread", you talk about "Accuracy", such that a gun
  with a negative accurracy means more spread.
* The min/max are defined such that 0 is always meant to be average for an unremarkable gun / item,
  meaning for an attribute that is mostly intended to become bigger when going towards more special
  items (e.g. Damage) will see a much higher maxv than abs(minv), or for an attribute that can mostly
  get worse (e.g. Accuracy) it may make sense abs(minv) is a lot bigger than maxv.
* In both cases though, it typically makes sense to extend in both the negative and positive direction,
  and must always include 0.
* The total range expressed by minv..maxv should be bigger for attributes that are more meaningful /
  interesting, i.e. Damage should have more range than gun kick back. Atrributes with more range get
  more points allocated in random picking. There is typically more positive range than negative and
  positive gets more points allocated.
* AttrFun is typically based on pow(constant, attrval) with some scaling applied, see examples in
  gun.lobster. "contstant" should be low for attribute that add a lot of value (such as Damage) and
  high for attributes that are less desirable, such that +1 to attrval of any attribute roughly
  makes the item equally more desirable.
  It often makes more sense for this function to return the negative version of whatever it is computing,
  i.e. return "Spread" instead of "Accuracy" since otherwise the caller would have to somehow invert
  the result of the pow().