# XForce Demo

Build magnets, tornadoes and gravity zones in Unreal Engine 5.9 with **XForce**. This repository contains the demo project and a short guide to using the plugin.

[Get XForce on Fab](https://www.fab.com/listings/7a8ae39d-873b-49f2-9719-d66688f628a0) · [Component settings](docs/settings.md) · [Discord](https://discord.gg/mqV52Qf)

![XForce force fields](docs/XForce.jpg)

## Run the demo

1. Install **XForce** for Unreal Engine 5.9 from Fab. The plugin is distributed separately.
2. Open `XForceDemo.uproject` and rebuild the C++ modules if prompted.
3. Press **Play** in the default map, `Content/XForceDemo/L_Demo`.

## Make a cube float upward

1. Place an **XForce Actor** in your level and select its **XForce Component**. You can also add the component to an existing Actor Blueprint.
2. Choose **Sphere**, set **Sphere Radius** to `500` and add **PhysicsBody** to **Detect Object Types**.
3. Choose **Directed**. Set both **Min Distance Force** and **Max Distance Force** to `(0, 0, 300)`. Leave the component unrotated so local Z points up.
4. Set **Enter Gravity Type** to **Disable** and **Exit Gravity Type** to **Enable**.
5. Place a cube inside the sphere. Set its collision preset to **PhysicsActor**, enable **Simulate Physics** and press **Play**.

The cube rises inside the field. Once it clears the sphere, gravity pulls it back down.

## Explore the Blueprints

Open `Content/XForceDemo/Blueprints` in the Content Browser.

| To see how to… | Open |
| --- | --- |
| Pull objects toward a magnet | `BP_MagnetActor` |
| Combine lift and rotation | `BP_SmallTornadoActor` or `BP_BigTornadoActor` |
| Handle forces in Blueprint | `BP_Box` or `BP_ExampleCharacter` |

See the [component guide](docs/settings.md) for force directions, filtering, gravity and Blueprint events.
