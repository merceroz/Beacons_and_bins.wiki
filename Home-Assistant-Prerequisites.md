I’m using the standard [[MQTT integration|https://www.home-assistant.io/integrations/mqtt]].

To see if your beacons and gateway are correctly set up in Home Assistant go to Settings \ Devices & services \ MQTT \ Configure and use the Listen to a topic section.  Enter the path to your gateway and click start listening.

<img width="495" height="678" alt="image" src="https://github.com/user-attachments/assets/c918b387-b0d0-4dbc-8fb5-d7277d9ac771" />

In Home Assistant, we store the beacon details, specifically the uuids and dmac values, in the [[secrets.yaml|https://github.com/merceroz/Beacons_and_bins/blob/main/secrets.yaml]] file.  This keeps the data in a single location, making it easy to update if any beacons get replaced, or when reusing the code posted below.

     beacon_red_uuid: "Put value here"
     beacon_red_uuid_alt: "Put value here"
     beacon_red_dmac: "Put value here"

The ‘alt’ uuid is used for the vibration alert.

