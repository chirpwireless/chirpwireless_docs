---
description: Connect a cellular GPS vehicle tracker to Chirp — OBD2, CAN bus, and standalone trackers, with nearly 1,500 models in the device catalog.
---

# Tracker Connector

Chirp goes beyond the walls of your home. The **Tracker connector** lets you bring a **vehicle GPS tracker** into Chirp, so your car, motorcycle, or camper shows up on the same dashboards and alerts as your sensors — live location, route history, speed, and whatever else the tracker reports.

<figure><img src="../.gitbook/assets/tracker-connector.jpg" alt="Add connector dialog with Tracker selected as the connector type"><figcaption></figcaption></figure>

## What it's for

The Tracker connector is for **cellular (GSM) vehicle trackers** — devices that send their location over the mobile network:

- **OBD2** plug-in trackers (into a car's diagnostics port)
- **CAN bus** trackers wired into the vehicle
- **Standalone GPS** vehicle trackers

Chirp's device catalog lists **nearly 1,500 tracker models**, so most popular trackers work out of the box. When you add the car, you type part of the model name and pick it from the search results; Chirp then gives you the address the tracker should report to.

These trackers almost always need an external power source or a vehicle connection (OBD2/CAN), which makes them a great fit for **cars, motorcycles, campers, trailers with a battery, boats, ATVs**, and similar — not for tiny battery-only room sensors.

> **Cellular trackers only — not LoRaWAN.** Some GPS trackers and tags use LoRaWAN instead of a mobile network. Those do **not** go through the Tracker connector — a LoRaWAN tracker connects through the [LNS Connector](lns-connector/README.md), just like your other LoRaWAN sensors. Use the Tracker connector for cellular/GSM vehicle trackers.

## Adding the Tracker connector

1. Click **Connectors** in the sidebar.
2. Click **Add connector**.
3. Choose **Tracker** from the **Connector type** dropdown.
4. Click **Add**.

That's it — the connector is created in one step. Each home can have **one Tracker connector**. (See [Setting Up a Connection](setting-up-a-connection.md) for the connection basics.)

## Connecting your tracker

When you register a tracker through this connector, its **Connection** details include three tracker-specific fields:

- **Unique ID** — your tracker's identifier
- **Device model** — pick your tracker from the model list
- **Url for GPS tracker** — the endpoint Chirp gives you; configure your tracker (in its own app or SMS settings) to send data to this URL

Configure the tracker to send its data to that URL; once it starts reporting, it appears in Chirp. For the full registration walkthrough, see [Adding Sensors](../devices/adding-sensors.md).

## Seeing where it's been

Name the digital device for the car, such as **Family Car**, and map its location readings. Add a dashboard Map widget to see its last known position and select a history range. See [Tracking What Matters](../dashboards/tracking-what-matters.md).

If the tracker fails, replace its connection on the same digital device and reconnect its existing measurements. Keeping those measurements lets the car retain its earlier location history. Follow [Replace your car's tracker](../devices/sensor-details.md#how-do-i-replace-my-cars-tracker).
