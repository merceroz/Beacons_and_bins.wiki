Now we can create trigger template sensors that update by listening to the relevant events raised by the automation.

Because I have 4 bins, and so 4 beacons, I use reusable blueprints for each sensor.  

The blueprints for the following are quite similar
* Beacon signal strength
* Beacon vibration
* Beacon battery percentage


      blueprint:
        name: Beacon signal strength
        description: Creates a sensor which holds the signal strength for a bluetooth beacon
        domain: template
        input:
          uuid:
            name: uuid of bluetooth beacon
      variables:
        input_uuid: !input uuid
      trigger: 
        - trigger: event
          event_type: beacon_message
          alias: "beacon"
        - trigger: time_pattern
          minutes: "/1"
          alias: "time"
      condition:
        - condition: template
          value_template: >
            {{ trigger.alias == "time" or (trigger.alias == "beacon" and trigger.event.data.uuid == input_uuid) }}
      sensor:
        device_class: signal_strength
        state: >
          {% if trigger.alias == "beacon" %}
            {{ trigger.event.data.rssi }}
          {% else %}
            {{ this.state }}
          {% endif %}
        availability: >
          {{ not (trigger.alias == "time" and this.attributes.trigger == "time") if this.state != "unknown" else false }}
        attributes: 
          trigger: >
            {{ trigger.alias }}

[[Link to code|https://github.com/merceroz/Beacons_and_bins/blob/main/blueprints/template/beacon_signal_strength_sensor.yaml]]

      blueprint:
        name: Beacon vibration event
        description: Creates a sensor which holds the vibration event for a bluetooth beacon
        domain: template
        input:
          uuid:
            name: uuid of bluetooth beacon
      variables:
        input_uuid: !input uuid
      trigger: 
        - trigger: event
          event_type: beacon_message
      condition:
        - condition: template
          value_template: >
            {{ trigger.event.data.uuid == input_uuid }}
      binary_sensor:
        state: "on"
        auto_off: 10
        device_class: "vibration"

[[Link to code|https://github.com/merceroz/Beacons_and_bins/blob/main/blueprints/template/beacon_vibration_sensor.yaml]]

      blueprint:
        name: Beacon battery level
        description: Creates a sensor which holds the battery level for a bluetooth beacon
        domain: template
        input:
          dmac:
            name: dmac of bluetooth beacon
      variables:
        input_dmac: !input dmac
      trigger: 
        - trigger: event
          event_type: beacon_battery
      condition:
        - condition: template
          value_template: >
            {{ trigger.event.data.dmac == input_dmac }}
      sensor:
        state: >
          {{ trigger.event.data.battery_remaining }}
        attributes:
          last_updated: >
            {{ trigger.event.data.time }}

[[Link to code|https://github.com/merceroz/Beacons_and_bins/blob/main/blueprints/template/beacon_battery_sensor.yaml]]

Each works in the following way
* Input
    * Takes the unique id, ie uuid or dmac, of the specific beacon
* Trigger
    * Listens to the relevant event
* Condition
    * Check to see if the event data’s beacon id matches the input id of the beacon
* State
    * Sets the state based on data from the event

Signal strength is also configured to set the state to be ‘unavailable’ if no signal is received for over 1 minute.  

Use the blueprints as follows.  Here we pass in the beacon values from the secrets file.  We also create a smoothed value for signal strength.

      template:
        # Red bin
        - use_blueprint:
            path: beacon_signal_strength_sensor.yaml
            input:
              uuid: !secret beacon_red_uuid
          name: Beacon Signal Strength Red
          unique_id: "8621916144438"
        - use_blueprint:
            path: beacon_vibration_sensor.yaml
            input:
              uuid: !secret beacon_red_uuid_alt
          name: Beacon Vibration Red
          unique_id: "4124010449399"
        - use_blueprint:
            path: beacon_battery_sensor.yaml
            input:
              dmac: !secret beacon_red_dmac
          name: Beacon Battery Red
          unique_id: "5082992911580"

      sensor:
        - platform: filter
          name: Beacon Signal Strength Smoothed Red
          entity_id: sensor.beacon_signal_strength_red
          filters:
            - filter: lowpass
              time_constant: 10
              precision: 0

[[Link to code|https://github.com/merceroz/Beacons_and_bins/blob/main/packages/beacons.yaml#L97-L116]]

[[Link to code|https://github.com/merceroz/Beacons_and_bins/blob/main/packages/beacons.yaml#L240-L248]]

As outlined above, the intended approach is to set the beacon presence as home / on or away / off based on whether we’re receiving messages from the beacon.  To do this we’ll count the number of messages over a 5 minute period, and if the count falls below a predetermined value we’ll set the presence as away.

To do this we create three sensors for each beacon:
* A ‘flip flop’ sensor – this is a binary sensor that changes state (on or off) each time a message is received from the beacon
* A statistics sensor that counts how many times the state of the ‘flip flop’ sensor has changed in the last five minutes – our messages count
* A presence sensor that updates based on the message count

      blueprint:
        name: Beacon flip flop sensor
        description: A sensor, the state of which, toggles between on and off, each time a bluetooth beacon message is received
        domain: template
        input:
          uuid:
            name: uuid of bluetooth beacon
      variables:
        input_uuid: !input uuid
      trigger: 
        - trigger: event
          event_type: beacon_message 
        - trigger: event
          event_type: gateway_alive
      condition:
        - condition: template
          value_template: >
            {{ trigger.event.data.uuid == input_uuid }}
      binary_sensor: 
        state: >
         {{ not ((this.state | default('on')) == 'on') }}

[[Link to code|https://github.com/merceroz/Beacons_and_bins/blob/main/blueprints/template/beacon_flip_flop_sensor.yaml]]

      blueprint:
        name: Beacon Presense
        description: Creates a sensor which holds the presense state for a bluetooth beacon
        domain: template
        input:
          beacon_message_count_entity:
            name: sensor with the beacon message count
      variables:
        input_beacon_message_count_entity: !input beacon_message_count_entity
      binary_sensor:
        # If the gateway is not present, eg wi-fi drops out, we cannot determine the state of the beacon
        # so we just return the current state of the sensor
        state: >
          {% if not is_state('binary_sensor.beacon_presence_gateway', 'on') %}
            {{ this.state }}
          {% else %}
            {{ states(input_beacon_message_count_entity) | int(0)  > 10 }}
          {% endif %}
        delay_off: 
          minutes: 5
        device_class: "presence"

[[Link to code|https://github.com/merceroz/Beacons_and_bins/blob/main/blueprints/template/beacon_presence_sensor.yaml]]

These are used as follows

      template:
          - use_blueprint:
            path: beacon_flip_flop_sensor.yaml
            input:
              uuid: !secret beacon_red_uuid
          name: Beacon Flip Flop Red
          unique_id: "9039533840711"
        - use_blueprint:
            path: beacon_presence_sensor.yaml
            input:
              beacon_message_count_entity: sensor.beacon_message_count_red
          name: Beacon Presence Red
          unique_id: "9072755331310"
      
      sensor:
        - platform: statistics
          name: "Beacon Message Count Red"
          entity_id: binary_sensor.beacon_flip_flop_red
          state_characteristic: count
          max_age:
            minutes: 5
          unique_id: "8320851621313"

[[Link to code|https://github.com/merceroz/Beacons_and_bins/blob/main/packages/beacons.yaml#L117-L128]]

[[Link to code|https://github.com/merceroz/Beacons_and_bins/blob/main/packages/beacons.yaml#L273-L279]]

You’ll note the beacon presence blueprint refers to a ‘sensor.beacon_presence_gateway’.  This is configured as follows.

      template:
      # Gateway
        - use_blueprint:
            path: beacon_flip_flop_sensor.yaml
            input:
              uuid: !secret gateway_uuid
          name: Beacon Flip Flop Gateway
          unique_id: "6003268177512"
        - binary_sensor:
            state: >
              {{ states('sensor.beacon_message_count_gateway') | int(0)  > 7 }}
            device_class: "presence"
            name: Beacon Presence Gateway
            unique_id: "8437563012603"

[[Link to code|https://github.com/merceroz/Beacons_and_bins/blob/main/packages/beacons.yaml#L226-L238]]

The intention here is that if home assistant is not receiving signals from the gateway, eg the wi-fi is down or someone unplugs the gateway, the presence state of the beacons does NOT update.  Without this logic, no messages because the gateway was down would be treated the same as no messages because the beacon is out of range.  With this logic, no messages because the gateway is down is ignored.
