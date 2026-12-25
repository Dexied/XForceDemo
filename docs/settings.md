# XForce component guide

[Back to the demo and quick start](../README.md)

## Shape and direction

Choose **Sphere**, **Box** or **Capsule** to define which objects are inside the field. Select the component in the viewport to see its bounds and yellow direction arrows. **Center Relative Location** moves the force center within the component’s local space without moving the bounds.

| Direction | Positive X points… | Example |
| --- | --- | --- |
| Centered | Toward the force center in 3D | Use positive X for attraction or negative X for repulsion. |
| Parallel | Toward the vertical axis through the center, at the target’s height | Add Y for swirl and Z for lift. |
| Directed | Along the component’s forward axis | Rotate a fan to change where it pushes. |

**Min Distance Force** is the vector at the center. XForce blends toward **Max Distance Force** over **Distance** in centimeters, then holds that value. Keep **Distance** above zero. Use identical vectors for constant strength.

## Targets and gravity

- Add each target’s collision object type to **Detect Object Types**. The target must allow collision queries.
- Enable **Affect On Simulated Physics** to move physics bodies directly. If the mesh is a child of a scene root, turn off **Affect On Root Component Only**.
- **Enter Gravity Type** controls gravity inside the field. **Exit Gravity Type** controls it on exit. Choose **None** to leave gravity unchanged at that stage.

## Custom Blueprint responses

Open `BP_ExampleCharacter` for an example. In your own Actor Blueprint, add **XForce Interface** under **Class Settings** and compile. On the field, enable **Affect On Interface** and include the target’s object type, such as **Pawn**.

- **Add XForce For Component** receives the force vector each update. Use it to drive your own movement logic.
- **On XForce Gravity Changed For Component** receives the requested gravity state. This event can repeat while the actor stays inside the field.

For actors implementing the interface, these events take priority over direct physics when **Affect On Interface** is enabled.

## Changing a field during play

Move or rotate the component to steer the field. XForce copies its settings on activation, so after changing a value such as radius or force, call **Deactivate** and then **Activate** on the component.
