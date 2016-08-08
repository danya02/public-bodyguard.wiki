This document describes, in maximum detail, technical, temporal and other problems allowing, that which this project is supposed to produce.

## Example of usage
Imagine the following scenario: A person walks in town at night, and notices that another person is following him. That first person presses a button on what looks like a watch, and, half a minute later, somebody looks out the window, yells "Hey! Get away from him, or I'll call the police!" The person following the first person is then scared off, and quickly leaves the scene.

You've just seen our system at work. The first person sensed that he was in danger, and pressed a button on their wristband. It sent a signal to a phone, which found a nearby person who was willing to help in such cases. Then, that person was notified, and he confirmed he was ready to help. Then he did that. (Because he was ready to.)

## Behind the scenes
The keywords **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**,  **MAY**, and **OPTIONAL** in this document are to be interpreted as described in RFC 2119.

The system has several users. Those users are divided in two groups. For the purposes of this document, those are called **Mobiles**, who move and send messages on them being endangered (Those messages are called **Events**.) and **Stationaries**, for those who don't move and receive **Events** via special stationary devices (hence the name).

A **Mobile** consists of a smartphone with a GPS module and a wireless button connected to said smartphone via Bluetooth (hereinafter called a wristband). When the wristband is pressed, the number of presses of the button. That number is called a danger level, and ranges from 3 (meaning a situation causing a person concern) to 1 (used only a situation in  which a person is about to, is, or has, incurred harm). Then, an **Event** starts being composed. It **MUST** contain a **Mobile**'s ID, an **Event**'s ID (both UUIDs), the **Mobile**'s longitude and latitude. The **Event** is then sent as JSON to a MQTT server. It is **RECOMMENDED** that the **Mobile** send an image taken from a camera when handling **Event** of danger level of 2 or 1. A server **SHOULD** record the data that was sent. Then the **Stationaries** receive the **Event** and determine if they should notify the user. They determine the distance from their position to the location in the **Event**, and, if it is in a range that the user set, it **MUST** attract the user's attention and notify him of the location of the **Event**. Depending on the device's construction, it **MAY** display a map. It **MUST** include a button that confirms that the user agrees to help resolve an **Event**.

In addition, the server **MUST** remove (or "cancel") **Events** of danger level 3 or 2 after a period of time. That is to protect the system from cases in which the user does not manually mark the resolution of an **Event** (despite the fact that he **SHOULD NOT** leave it to be done by the server). If no **Stationaries** reply to an **Event**, it **SHOULD** be submitted to law enforcement. The protocol to do that **

An **Event** **MUST** be sent to the MQTT server serialized as JSON, as described in RFC 7159, through a topic associated with **Events**, `/user/event` by default. Those are the fields that an **Event** **MUST** contain:

- `uuid` - **Mobile**'s Unique ID, any unique string, but **SHOULD** be a UUID.

- `euid` - **Event**'s Unique ID, any unique string, but **SHOULD** be a UUID generated from a host ID and the current time.

- `level` - danger level of **Event**, integer, 1~3.

- `location` - **Mobile**'s location at **Event** submission, in form of `[latitude, longitude, altitude, accuracy]`

If an **Event** has associated data (which it **MAY**), it **MUST** be sent in a binary format through the MQTT server in a separate topic, `/user/blobs` by default. A message **MUST** contain, in order:

1. A name of the file, including the extension. It **SHOULD** include the associated **Event**'s ID.

2. The string sequence `::`.

3. The binary contents of the file.

If an **Event** is to be canceled by the user, the message informing the server of that **MUST** be sent to another topic (`/user/cancel` by default), containing, in order:

1. The **Mobile**'s ID.

2. The string sequence `::`.

3. The **Event**'s ID.

The messages to describe the **Stationaries**' replies to **Events** **MUST** be sent to a separate topic (`/user/replies` by default) and contain the following:

1. The **Stationary**'s ID.

2. The string sequence `@`.

3. The **Event**'s ID.

4. Either `1` (agreement) or `0` (denial).
