In the setup described in the original article, each individual sensor for each beacon is configured as an MQTT sensor which updates on any message packets received from the gateway.  The code for each sensor iterates through the individual messages within the message packet, looks for any messages that match, eg on the beacon uuid, and then updates the state of the sensor.  Because the iteration and matching all happens within a value template within each sensor, the sensor ‘updates’ on the receipt of every message package, even if there are no matching messages and the state does not in fact update.

As the author notes this is due to the way the gateway packages up messages from multiple beacons into a single message package.

The upshot is that all the beacon sensors configured in Home Assistant update every time the gateway sends a message.  Even if the specific beacon associated with that sensor did NOT send a message.  This makes it’s problematic to detect when a beacon is out of range and the gateway is not receiving messages for it. Therefore I implemented a different approach.

* Create a single MQTT sensor to listen to the gateway
* Have an automation triggered on the update to the MQTT sensor that
* Raises an event for each individual message in the gateway message package
* Create beacon sensors based on these event 
