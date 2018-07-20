# Overview

The HEBI Robot Configuration Format (HRDF) has a root "robot" XML element, which contains a number of "robot model element" XML elements.  The structure of these robot model elements describe how they are connected.

The current version of HRDF format is described in the FORMAT.md file in this repository.  This wiki mainly serves as a location for documenting desired future features/revisions.

## Future version changes:

* Adding an `<end-effector>` element.
* Integrating joint limits
* Integrating velocity and effort limits.
* Robot Elements tag: change from "one output interface" to "zero or more output interfaces"; potentially clarify this in the actuator, link, bracket, rigid body, and joint tags.
* `actuator` element: add the following optional attributes:
*- `family` (string) Can be used to look up an associated group of physical modules if desired. Defaults to the `robot` ancestor element's value if not given.
*- `name` (string) Can be used to look up an associated group of physical modules if desired. Default is empty string.
*- `torque_offset` (floating point, Nm) Can be used to set a constant torque offset (e.g., to approximate an added spring).  Defaults to "0".
* Note conflicts on output rotation and translation for rigid bodies: is the default "not given" or "identity"?  If this is given, can we define "output" child elements"  If so, can that "output" element define its own rotation and translation?
* Output element: see proposed element description below.
*- Should we allow any "output" elements on a one-output body? Or force the element list / "chain" style here?
* Add the following optional attributes to the `robot` element:
*- `family` Can be used to look up an associated group of physical modules if desired; this serves as the default value of the `family` attribute on each `actuator` element. Default is empty string.
* Define what implementations supporting e.g., 2.0.0 need to support in terms of the "version" string and backwards compatibility.
* Think about changing "rot" and "trans" to "rotation" and "translation"?
* Add support for xyz/rpy format?  Beware of Euler Angle hell here...
* Should the "joint"'s "axis" attribute be called "type" for consistency?
* Should we allow some but not all of the override parameters?  Should be allow overriding the "output" position of any elements?
* Should we add support for sin(), cos(), and tan() in our floating point description?
* Is the "torque-offset" attribute useful?  Should we instead add a real spring element, and try to do something crazier to estimate it's effects on the torque?
* Do we need to support some some of "sub tree reference"?  E.g., to load in Edward, the demo code would want to just start with a robot model for each arm.  If we pass in a "root body" reference when parsing the file (e.g., find the element with a given family/name), we could then extract just that sub tree (in this case, a pure kinematic chain).
* Extending the above "subtree" idea -- what about "start + end" references?
* If we support 'trees', we should allow for "tree-less" implementation support.  In this case, the existence of more than one output interface can be ignored, and any XML files with more than one output interface specified are invalid.


### `<output>`
Output element(s) can be added to any robot model element (actuator, link, bracket, rigid body, joint).

**Optional Attributes:**

- `rot` (3x3 rotation matrix, row-major) the orientation of the output relative to the input interface (defaults to identity or built-in robot model element's value)
- `trans` (3x1 vector) the offset (x,y,z) of the output relative to the input interface (defaults to (0,0,0) or built-in robot model element's value)

**Notes/Constraints:**

For built in types (actuator, link, bracket), you may not have more than the number of outputs that the object defines.  You may omit unused outputs after the last used output.

For joints, you may only have one output element.

For joints and built-in types, you may not have "rot" or "trans" attributes.

## Additional content for "Connecting Robot Model Elements section

(This should get added in some form when "output" elements are added, and tree structures are supported)



To form tree structures, or explicitly attach an `<elem>` to a specific output of a multi-output body (e.g., leg "2" on a hexapod), you must use the `<output>` element. The code below demonstrates attaching `<elem2>` to the first output of `<elem1>`:

```
<robot>
  <elem1>
    <output>
      <elem2/>
    </output>
  </elem1>
</robot>
```

Below demonstrates attaching `<elem2>` to the _second_ output of `<elem1>`.  Note the use of an empty `<output>` element:

```
<robot>
  <elem1>
    <output/>
    <output>
      <elem2/>
    </output>
  </elem1>
</robot>
```

You can use multiple "output" elements to explicitly attach multiple children; see this fictitious "hexapod body" 
example, with only four legs attached

```
...
<bracket type="XHexapodBody">
  <output>
    <elem1/>
  </output>
  <output/>
  <output>
    <elem2/>
  </output>
  <output>
    <elem3/>
  </output>
  <output/>
  <output>
    <elem4/>
  </output>
</bracket>
...
```


# Test cases

Here are some examples for some unit tests to handle some of the common and edge cases; more should be added!

## Fundamental

- parsing of various matrices (tab delineated, multiple space delineated, spaces before first number, wrong number of elements, not-actually-a-valid-rotation, etc)
- parsing of various vectors (see matrix formatting cases)
- check default values for com, output, etc. on rigid bodies
- check that mass/com "offsets" work properly: they offset by the correct amount, but don't affect other properties.
- check that mass/com "overrides" work properly: they offset by the correct amount, but don't affect other properties.
- create example library -- one for each kit -- and assert that the computed output positions and center of mass positions match for a vector of zero positions, as well as assorted random joint angles.  Only test non-tree kits.

# Tree support

Allowed cases:
- parsing of empty `<output>` elements should not fail
- Mixed index/non-index usage of `<output>` element children for different parents, as long as there is consistency in each single parent
- `<output>` contains a chain of model elements.
- `<output>` contains a child element with multiple `<output>` elements (allowed)
- Check parts of the "example library" above that contain trees.

Error cases:
- The number of `<output>` elements exceeds the allowed number for a built in type






