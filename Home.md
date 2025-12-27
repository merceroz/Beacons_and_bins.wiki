My starting point for this project was this excellent [[article|https://www.kyleniewiada.org/blog/2024/06/bluetooth-beacon-waste-bins/]].

And I have these
* [[Beacons|https://bluecharmbeacons.com/product/bluetooth-ble-ibeacon-bc04p-multibeacon-water-resistant-with-motion-sensor/]]
* [[Gateway|https://bluecharmbeacons.com/product/bcg04-ble-gateway-beacon-scanner/]]

Ultimately, I couldn’t get the approach in the article to work.  Whilst the signal strength approach outlined does work for a single beacon with clean line of sight, I couldn’t get consistent signal strength behaviour across multiple beacons and bins, with multiple, varying obstacles between the beacons and gateway.

So rather than using high or low signal strength to detect the location of the bins, I changed to an approach where:
* The beacons were set to a lower power setting
* The gateway was located as near to the bins as possible
* If the gateway receives a beacon signal the bin is not put out / is home
* If the gateway receives no beacon signal the bin is out / on the street

This then exposed some limitations with the outlined home assistant implementation – some of which is mentioned in the article.  So I had to change the approach within home assistant.

* [[Beacon Configuration|1 Beacon configuration]]
* [[Home Assistant Prerequisites|2 Home Assistant Prerequisites]]
* [[Home Assistant Approach|3 Home Assistant Approach]]
* [[MQTT and Event Configuration|4 MQTT and Event Configuration]]
* [[Beacon Sensor Configuration|5 Beacon Sensor Configuration]]
* [[Bin Sensor Configuration|6 Bin Sensor Configuration]]
* [[Automation and Alert Configuration|7 Automation and Alert Configuration]]

