---
description: Combine readings from several sensors, transform them with CEL, and handle offline sensors with a fallback path.
---

# Data Enrichment and Expressions

**Data enrichment** adds another sensor's latest reading, or a value calculated over a period such as the average of the last 24 hours, to a running Chirp automation. Use it when one reading is not enough—for example, when an indoor-temperature automation also needs the outdoor temperature before deciding whether to send an alert.

Fetching, calculating, and choosing are different jobs. An **Enrichment** node fetches the latest stored reading or calculates one value from all readings of a period. A **Script Task** evaluates an expression—a short formula—to calculate a value such as the indoor/outdoor difference. An **Exclusive Gateway** uses a condition to choose the next path.

Have the other sensor registered and reporting, then add enrichment to an existing [automation](../your-first-automation/create-an-automation.md). Check the reading's timestamp when freshness matters: the latest stored value may be old if a sensor has stopped reporting.

## Enrichment: Pulling Data from Another Sensor

An **Enrichment** node fetches the most recent reading from a different sensor — one that is not the source sensor for this automation. This lets you bring in context from anywhere in your home.

### How to Add an Enrichment Node

1. Drag an **Enrichment** node from the palette onto the canvas (it has a download icon).
2. Connect it to the flow where you need the additional data — typically right after the Start Event, before any decision-making.
3. Click the Enrichment node to open its properties panel.
4. Configure:

| Field | What to enter |
|---|---|
| **Name** | A descriptive label — for example, "Get outdoor temperature" |
| **Device** | A searchable autocomplete dropdown — start typing and select the device that has the sensor you want to fetch from. |
| **Sensor** | A filtered dropdown that appears after you choose a device — select the specific sensor on that device. |
| **Variable name** | The name you will use to reference this data in later nodes — for example, `outdoor_temp` |
| **Historical data** | A block with a **Value** choice. **Latest value** uses the most recent reading available when the automation runs — the outdoor temperature as it stands right now. **Over time** calculates a value from a whole period; see [Use the average of a day](#use-the-average-of-a-day-or-another-period). |

5. Click **Save** in the properties panel.

### Use the average of a day or another period

A single reading can mislead: someone opens the freezer for a minute and the temperature jumps. With **Over time**, the automation uses all readings of a period instead.

1. Under **Value**, select **Over time**. It is available for sensors that report numbers.
2. Choose the **Time range**: **Last 24 hours**, **Last 7 days**, **Last month**, **Rolling range** (the last days, weeks or months; you enter how many) or **Recurring range** (part of a calendar day, week, month or year, such as the whole of yesterday).
3. Choose the **Calculation method**:

| Method | Result |
|---|---|
| **Average** | The average of the readings |
| **Total** | The sum of the readings. Not for meters that already count up |
| **Minimum** / **Maximum** | The lowest or the highest reading |
| **Change during period** | The last reading minus the first. Use it for meters that count up, such as water or energy |
| **Range** | The highest reading minus the lowest |

<figure><img src="../../.gitbook/assets/chirp-automation-day-average.jpg" alt="The Data Enrichment panel in Chirp with Over time selected, Last 24 hours and Average"><figcaption><p>This step gives the automation the average of the last 24 hours.</p></figcaption></figure>

The result is in `vars.<variable_name>.value`. How far back you can go depends on how long your plan keeps readings: a period that needs a bigger plan stays in the list with the plan's name beside it. If the period contains no readings, the step fails, so add [error handling](#handling-errors-what-if-a-sensor-is-offline).

### Using the Enriched Data

After the Enrichment node runs, the fetched reading is available to every downstream node as `vars.<variable_name>`. For example, if your variable name is `outdoor_temp`, you can reference:

| Variable | What it contains |
|---|---|
| `vars.outdoor_temp.value` | The sensor's most recent reading |
| `vars.outdoor_temp.sensor_id` | The sensor's identifier |
| `vars.outdoor_temp.timestamp_ms` | When the reading was taken (milliseconds) |

You can use these in any CEL expression downstream — in Script Tasks, gateway conditions, or alarm messages.

## Script Tasks: Transforming and Computing

A **Script Task** runs a CEL expression that can transform data, compute new values, or prepare variables for decisions. You already used one in the first tutorial to classify a reading. Here, Script Tasks become even more useful because you can combine data from the source sensor and the enriched sensor.

You are still not writing an application from scratch here. The automation remains a visual BPMN flow, and the Script Task is the focused place where you add the exact expression the flow needs.

### Example: Compute a Temperature Difference

After enriching your automation with the outdoor temperature, you might want to know how much warmer or cooler your home is compared to outside:

```cel
{"temp_delta": vars.value - vars.outdoor_temp.value}
```

This creates a new variable, `vars.temp_delta`, that holds the difference. A downstream Exclusive Gateway can then check:

- `vars.temp_delta > 10` — "The house is more than 10 degrees warmer than outside" (possible heating issue in summer)
- `vars.temp_delta < -5` — "The house is more than 5 degrees cooler than outside" (possible heating failure in winter)

### Example: Classify a Wine Cellar Reading

If you monitor both temperature and humidity in your wine cellar (with enrichment for humidity and temperature as the trigger), you could classify the overall condition:

```cel
{"cellar_status": vars.value > 18 ? "too_warm" : vars.value < 10 ? "too_cold" : "ideal"}
```

Then in a second Script Task or the gateway conditions, combine it with humidity:

```cel
{"needs_attention": vars.cellar_status != "ideal" || vars.humidity_reading.value > 75}
```

### More CEL Patterns for Home Use

Here are some expressions that come in handy around the house:

**Percentage calculation:**
```cel
{"moisture_pct": (vars.value / 1023.0) * 100}
```

**Rounding a number to a readable string:**
```cel
{"display_temp": string(int(vars.value * 10) / 10.0)}
```

**Combining text with values for alarm messages:**
```cel
"Indoor: " + string(vars.value) + " / Outdoor: " + string(vars.outdoor_temp.value) + " (delta: " + string(vars.temp_delta) + ")"
```

## Putting It Together: Indoor vs. Outdoor Temperature

Here is a complete automation pattern that compares indoor and outdoor temperature and alerts you if the difference is unusually large:

```
Start Event (Living Room Temp Sensor)
       |
  Enrichment ("Get outdoor temperature")
       |
  Script Task ("Compute delta")
       |
  Exclusive Gateway
      / \
     /   \
  [Large   [Normal - Default]
   delta]       |
    |        End Event
 Set Alarm
 ("Unusual temp difference")
    |
 End Event
```

The Script Task contains:
```cel
{"temp_delta": vars.value - vars.outdoor_temp.value}
```

The gateway condition for the alert path:
```cel
vars.temp_delta > 15 || vars.temp_delta < -10
```

The Set Alarm motivation message:
```cel
"Indoor temperature is " + string(vars.value) + " but outdoor is " + string(vars.outdoor_temp.value) + " — difference of " + string(vars.temp_delta) + " degrees"
```

## Handling Errors: What If a Sensor Is Offline?

The outdoor sensor might be offline, out of battery, or temporarily unreachable. If the Enrichment node cannot fetch a reading, what happens?

Without error handling, that path of your automation simply stops — no alert, no notification, just silence. That is not ideal.

The solution is a **Boundary Error Event** — a small error-catching node that attaches to the Enrichment node and gives you a fallback path.

### How to Add Error Handling

1. Drag a **Boundary Error Event** from the palette and drop it onto your Enrichment node. It snaps to the edge of the node (a small circle with a lightning bolt).
2. Click the Boundary Error Event to open its properties panel. You will see three fields:

| Field | Purpose |
|---|---|
| **Name** | A label for this error catch on the canvas — for example, "Sensor offline" |
| **Error code** | A label you can use to describe the error type for your own reference. This is for documentation purposes only — the boundary event catches all errors from its parent node regardless of the code value. |
| **Message** | A label for the error scenario. Like the error code, this is for your own reference and does not affect which errors are caught. |

3. Draw a single outgoing connection from the Boundary Error Event to a fallback action — this could be a Set Alarm node that tells you the sensor is offline, or an End Event if you simply want to skip the automation when data is missing.

For the fallback alarm, you might use a motivation message like:

```cel
"Could not reach the outdoor temperature sensor — automation skipped this cycle"
```

### The Pattern with Error Handling

```
Start Event (Living Room Temp Sensor)
       |
  Enrichment ("Get outdoor temperature")
       |                \
       |           [Error] Boundary Error Event
       |                         |
  Script Task              Set Alarm ("Sensor offline")
       |                         |
  Exclusive Gateway          End Event
      / \
     /   \
  [Alert] [Normal]
    |       |
    ...    ...
```

This way, you are covered whether the second sensor is working or not. Your automation handles the happy path and the failure path gracefully.

## Tips

- **Name your enrichment variables clearly.** `outdoor_temp` is much easier to work with than `enrichment_1` when you revisit the automation weeks later.
- **Place enrichment early in the flow.** Fetch additional data before you need it — do not place an Enrichment node inside a branch that might not execute.
- **Always add error handling to enrichment nodes.** Sensors go offline. Batteries die. A brief fallback path takes two minutes to set up and saves you from silent failures.
- **Keep Script Task expressions focused.** One transformation per Script Task is easier to understand and debug than cramming everything into a single expression.

For a complete list of CEL operators, functions, and patterns, see the [CEL for Home Automations](../reference/cel-for-home-automations.md) reference. For details on how each node type behaves, see the [Automation Node Guide](../reference/automation-node-guide.md).
