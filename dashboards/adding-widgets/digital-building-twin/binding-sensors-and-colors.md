---
description: Link a sensor reading to objects in your 3D home and set color rules so the door, room, or basement reacts live.
---

# How do I connect sensors and colors to a 3D model?
This is the step that makes the whole thing worthwhile. Up to now your model is a nice 3D drawing of your home. Connecting sensors brings it to life: a sensor says "open" and the garage door turns red; a sensor reads 26 °C and the nursery shifts from green to amber.

A **connection** links one sensor reading to one or more objects in your model, along with the color rules that decide what color those objects show. This page walks through making that link.

## How do I open the Sensors panel?
On the bottom toolbar, click **Sensors**. The Sensors panel opens. This is where every connection is set up.

## How do I add a data source?
A data source is one of your devices.

1. Click **Add datasource**. A new card appears.
2. Click **Choose device** and pick the device you want to use.
3. The card now shows the device's name. For more devices, add another data source for each one.

## How do I add a metric?
Each device has its own individual readings, called **metrics**.

1. On the data-source card, click **Add metric**.
2. In the **Device metric** dropdown, pick the reading you want — temperature, the door's open/closed state, moisture, and so on.
3. Add more metrics if the device has more readings you want to use.

Each metric is one connection. A sensor that reports both temperature and humidity gives you two metrics, and you can connect each one to different things.

## How do I connect a metric to objects?
1. On the metric, click **Configure**. The metric switches into connect mode and its editor opens up.
2. A hint appears in the editor: **Click objects on the scene to bind them**.
3. Click any object in your 3D model — the garage door, a room's wall, a bed, the fridge. Each one you click is linked to this metric and shows up in the editor's **Bound** list.
4. Link as many objects as the reading should control. To unlink one, remove it from the Bound list.
5. When you're done, click **Done**.

One metric can drive several objects at once. Connect a single room-temperature sensor to every wall of that room and the whole room changes color together. The metric's **Bound** count tells you how many objects it's currently linked to.

## How do I choose the colors?
The metric's editor is where you set the colors. Two things decide what an object shows:

* **Default color** — the color used when none of your rules match. Set it with the color picker in the editor.
* **Conditions** — the rules that turn readings into colors. Click **Add condition** to make one. Each condition has:
  * a **color**,
  * a **Name** (a label like "Open," "Too warm," "Leak"),
  * a **Data type** — **Number**, **String**, or **Boolean**,
  * and a test that depends on the type:
    * **Number** — a **From** / **To** range. The rule matches when the reading is inside it.
    * **String** — a single **Value**. The rule matches when the reading is exactly that word.
    * **Boolean** — a **True** / **False** setting. The rule matches a true/false reading.

The rules are checked in order, and **the first one that matches wins**. If none match, the object shows the default color. This is the same color-rule system you already use on your other widgets — see [Conditions](../conditions.md) for the full details.

## What is in the metric's editor?
When you click **Configure** on a metric, its editor opens with these parts, top to bottom:

1. **Unit** and **Default** color.
2. **Bound** — the objects this metric colors.
3. **Conditions** — your color rules.
4. **Opening** — doors and windows that swing open with the reading.
5. **Motion** — an object that travels along a path with the reading.
6. **Value** — the test slider, shown while the sensor has no live data yet.

Colors, Opening and Motion can all live on the same metric. A garage door can turn red and swing open at the same time, driven by one sensor.

## How do I make doors open with a sensor?
Colors tell you a door is open. With **Opening**, you actually see it open in the 3D model, and by how much. A contact on the front door, the garage door or the door to the cellar can swing its door on screen, so a single look at the model shows which doors in your home stand open right now. Doors swing open up to 90 degrees; windows, sliding doors and gates do not move yet.

1. Open the **Sensors** panel, then click **Configure** on the metric that reports the door or window (for example, the garage door contact).
2. Scroll to the **Opening** section and switch it on. Its caption reads "Open doors and windows by this value", and the hint "Click doors or windows on the scene" appears right away.
3. Click every door or window in the model that this reading should move, or click their names in the **Scene** list on the left. Each one joins the list in the section.
4. Click **Done** when your list is complete. To add more later, click **Choose doors and windows**.
5. To take a door off the list, use the remove control on its row. An empty list says "No doors or windows yet".
6. Fill in **Value when closed** and **Value when fully open**. For a simple open/closed contact, use `0` and `1`. For a door opener that reports an angle, use the angle range it sends, for example `0` and `90`.
7. Save the editor.

**What you see afterwards**

* The door opens in proportion to the reading. Halfway between the two values means half open. Readings beyond either value are treated as fully closed or fully open.
* A contact sensor that reports true or false works without any conversion: true counts as `1`, false as `0`. Numbers sent as text are understood too.
* If your sensor counts the other way round (a higher number means more closed), simply enter the larger number in **Value when closed**. The door still moves the right way.
* Hinged doors swing up to a right angle. Between two readings the door glides to its new position instead of jumping.
* While no reading has arrived, the door stays exactly as you drew it. Opening never changes your saved model, and a color from another rule stays on the door while it moves.
* It behaves the same in the editor preview, on your dashboard and in an installed application.

Only things that can actually open can be picked. An empty doorway without a door, and fixed, bay or bow windows, are ignored when you click them.

<figure><img src="../../../.gitbook/assets/chirp-dbt-binding-opening.jpg" alt="A furnished home in the Digital Building Twin editor with its interior doors standing open. The sensor settings show the Opening section switched on with six doors listed, Value when closed 0 and Value when fully open 90"><figcaption><p>Every door linked to the reading swings open in the 3D model.</p></figcaption></figure>

## How do I move an object along a path with a sensor?
Some things in your home move around: a robot vacuum crossing the living room, a sliding gate, a toy train on its track. With **Motion**, an object from the library travels along a straight line in the model according to a reading, so you see where it is instead of reading a number.

Before you start, place the object in the model where its path should begin, for example the robot vacuum at its charging dock. If it should face its direction of travel, turn it toward the far end now.

1. Open the **Sensors** panel and click **Configure** on the metric that reports the position, such as the distance the vacuum has covered.
2. Scroll to the **Motion** section and switch it on. Its caption reads "Move an object along a path by this value".
3. The hint "Click an object on the scene" appears as soon as the section is on.
4. Click the object in the model or in the **Scene** list. Its name now shows in the section (before you pick, it says "No object yet"). To pick a different object later, click **Choose object**.
5. Click **Set end point**. The hint "Click the end of the path on the scene" appears.
6. Click the spot on the floor where the path should end. The section shows its coordinates, or "End point not set" until you click. The path always starts where the object stands.
7. Fill in **Value at start** and **Value at end** — the readings that mean "at the dock" and "at the far wall".
8. Optionally tick **Face the direction of travel**. The object then turns around when it heads back toward the start.
9. Save the editor.

**What you see afterwards**

* The object sits along the path in proportion to the reading. Readings beyond either value keep it at that end.
* Between readings it glides at a steady pace to the new spot.
* With no reading yet, it stays where you placed it.
* It moves the same way in the editor preview, on your dashboard and in an installed application.

Each object can have one motion. Only free-standing objects can move; things fixed to a wall or ceiling, like a wall lamp, cannot.

<figure><img src="../../../.gitbook/assets/chirp-twin-motion-robot-vacuum.jpg" alt="A furnished home in the Digital Building Twin editor with a robot vacuum partway across the dining room. The sensor settings show the Motion section switched on: Robot Vacuum chosen, end point set, Value at start 0, Value at end 1200 and Face the direction of travel ticked"><figcaption><p>A robot vacuum following its position reading across the dining room.</p></figcaption></figure>

## How do I test a color rule?
The metric's editor has a **Value** slider. If the sensor isn't sending live data yet, drag the slider and watch your objects change color in real time — it's the quickest way to check your rules before the model goes on a dashboard.

The slider's range fits the metric. It covers the values you entered for **Opening** and **Motion** and the ranges of your Number conditions, so a garage door set to `0`–`1` or a window set to `0`–`90` can be tried across its whole travel. Drag it to watch doors swing and objects move as well as colors change. The test value is only for trying things out and is not saved with the widget.

Once the device is reporting, the editor shows the real **Current value** (neatly rounded to two decimals) and the model follows your live readings.

## What are some examples of sensor bindings?
**Is the garage door open?** Connect a door sensor's open/closed metric to the garage door object. Add two rules: when the value means "open," show red; when it means "closed," show green. One look at the model and you know.

**Is the nursery too warm?** Connect a temperature sensor to the nursery's walls. Add Number rules: 18–22 °C green ("Just right"), 22–25 °C amber ("Warm"), and set the default to red for anything hotter. The room's color tells you the comfort level at a glance.

**Is the basement dry?** Connect a leak sensor to the basement floor. A Boolean rule — wet `true` → blue — turns the basement blue the instant water is detected.

**Is anyone in the home office?** Connect a motion or occupancy sensor to the home-office room. Occupied shows one color, empty another — so you can see if the room is in use before you walk in for a call.

These are just a starting point. Any sensor in your Chirp setup can be wired to any object in the model — however you'd describe what a reading means for a spot in your home, you can make the model show it. Let your own home give you the ideas.

## What are good habits for connecting sensors?
* Give your objects clear names in the **Scene** panel before you connect — clicking the right door is much easier when it's labeled "Garage door."
* Connect one metric to several objects when they share a reading; use separate metrics when each thing has its own sensor.
* Use the test slider to check every rule before you save.
* Keep your rules simple — two or three colors (good / warning / problem) usually say more than a long list.

## See also

* [Conditions](../conditions.md) — The full color-rule reference
* [Pins and live readings](drop-pins-and-live-values.md) — Show the actual number in the model
* [Placing objects](placing-objects.md) — Add the objects sensors connect to
* [Object library](object-catalog.md) — Find doors, windows and the Robot Vacuum to animate
