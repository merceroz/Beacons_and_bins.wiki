Create an **MQTT sensor** to read the message packets coming from the Bluetooth beacon gateway.  

    mqtt:
      sensor:
      - name: Beacon Gateway
        unique_id: "7526192088709"
        state_topic: bluecharm/publish/BC57291585D4
        value_template: >
          {{ as_datetime(value_json.obj[0].time + '+00:00') | as_local() }}
        json_attributes_topic: bluecharm/publish/BC57291585D4
        json_attributes_template: >
          {{ value_json | tojson }}

[[Link to code|https://github.com/merceroz/Beacons_and_bins/blob/main/packages/beacons.yaml#L1-L10]]

The sensor returns the date time as the state.  The date time is used to guarantee a new value each time a MQTT message packet is received.  We need the state to update each time to trigger the automation in the next stage.  

The message(s), ie the part we’re interested in, is stored within the sensor’s attributes.

Use Developer Tools \ States to view the sensor and its current value.

<img width="904" height="416" alt="image" src="https://github.com/user-attachments/assets/3cfbd5fe-277a-41ce-9627-cd8816f2c65c" />

An automation is used to read the message package – ie the attributes of the MQTT sensor just created – and raise an event for each individual message.

To be clear, the message package in the above screenshot has two individual beacon messages which will in turn raise two separate events.

    automation:
      - id: "3057270929235"
        alias: Beacon Gateway Automation - split messages and raise events
        triggers:
          - entity_id: sensor.beacon_gateway
            trigger: state
        action:
          - choose:
              - conditions:
                  - condition: template
                    value_template: >
                      {{ states.sensor.beacon_gateway.attributes.msg == "advData" }}
                sequence:
                  - alias: "Iterate through each obj element of the json and raise a separate event for each"
                    repeat:
                      for_each: >
                        {{ states.sensor.beacon_gateway.attributes.obj }}
                      sequence:
                        - variables:
                            message: >
                              {{ states.sensor.beacon_gateway.attributes.obj[repeat.index - 1] }}
                        - choose:
                            - conditions:
                                - condition: template
                                  value_template: >
                                    {{ message.type == 8 }}
                              sequence:
                                - event: beacon_battery
                                  event_data:
                                    battery_remaining: >
                                      {% set stock_voltage = 3000 %} 
                                      {% set voltage_range = 550 %} 
                                      {% set current_voltage = message.vbatt %} 
                                      {% if current_voltage >= stock_voltage %}
                                        {% set remaining_life = 100 %}
                                      {% elif current_voltage > (stock_voltage - voltage_range) %}
                                        {% set remaining_life = int((current_voltage - (stock_voltage - voltage_range)) / voltage_range * 100) %}
                                      {% else %}
                                        {% set remaining_life = 0 %}
                                      {% endif %}
                                      {{ remaining_life | int }}
                                    dmac: |
                                      {{ message.dmac }}
                                    time: |
                                      {{ as_datetime(message.time + '+00:00') | as_local() }}
                                    time_orig: |
                                      {{ message.time }}
                            - conditions:
                                - condition: template
                                  value_template: >
                                    {{ message.type == 4 }}
                              sequence:
                                - event: beacon_message
                                  event_data:
                                    dmac: |
                                      {{ message.dmac }}
                                    uuid: |
                                      {{ message.uuid }}
                                    rssi: |
                                      {{ message.rssi }}
                                    time: |
                                      {{ as_datetime(message.time + '+00:00') | as_local() }}
                                    time_orig: |
                                      {{ message.time }}
              - conditions:
                  - condition: template
                    value_template: >
                      {{ states.sensor.beacon_gateway.attributes.msg == "alive" }}
                sequence:
                  - variables:
                      message: >
                        {{ states.sensor.beacon_gateway.attributes }}
                  - event: gateway_alive
                    event_data:
                      gmac: |
                        {{ message.gmac }}
                      uuid: |
                        {{ message.gmac }}
                      subaction: |
                        {{ message.subaction }}
                      wanIP: |
                        {{ message.wanIP }}
                      time: |
                        {{ as_datetime(message.utc) | as_local() }}

[[Link to code|https://github.com/merceroz/Beacons_and_bins/blob/main/packages/beacons.yaml#L12-L10]]

The gateway sends two message types indicated by the value in the msg json key value pair, with a further breakdown by type:
* msg: advData – this is the data from the beacons 
   * type: 4 – signal strength data
   * type: 8 – battery data
* msg: alive – this is data from the gateway

This gives us three message types and so three events.
* beacon_message – data about the signal strength
* beacon_battery – data about the beacon battery level
* gateway_alive – data about the gateway

To view the events, after the automation is up and running, use Developer Tools \ Events.  Enter the name of the event in the Listen to Events section and click the Start Listening button.

<img width="656" height="412" alt="image" src="https://github.com/user-attachments/assets/58d728ce-dc28-46fa-a6db-4e00742dfc27" />


