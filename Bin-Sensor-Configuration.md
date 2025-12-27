With the beacon data now readily available in Home Assistant we can create a sensor for each bin.  Each bin sensor would take the bin cycle calendar sensor states and the states of the Bluetooth beacons, and allow us to track the state of the bin.

I don’t outline the calendar and ‘bin tomorrow’ and ‘bin today’ sensor configuration here – I take the same approach as the original article and the code is [[here|https://github.com/merceroz/Beacons_and_bins/blob/main/packages/bins.yaml#L29-L81]].

The typical bin state cycle for the bin sensor will be:

**Home --> Put Bin Out --> On Street --> Emptied --> Home**

We can then combine the individual bins into a ‘all bins’ sensor and use this to trigger the automations and notifications we want.

I note there’s some dependencies here.  If you try to implement the yaml one piece at a time it will likely not work.  You need all the sensors and some of the automation in place for this to work properly.

By way of example, I have 1 red bin, 1 yellow bin and 2 green bins.  The red bin goes out every week, and yellow and green alternate.  A valid scenario is that both green bins go out, one goes out, or none go out on green bin day.  If, for example, one full green bin is on the street, and the empty one is by the house, then you don’t want to keep getting reminders to put the (empty) green bin out.  To address this, the logic implemented is that if bins are out on the street for 10 mins we assume that you’ve put all the bins out that need to go out, and so any bins not yet put out are changed from state ‘Put Bin Out’ to ‘Home’, which indicates to the automation that no further action is needed.  So to determine the state of one bin, we depend on the state of the other bins.

Again the sensor is created using a blueprint.

      blueprint:
        name: Bin
        description: Bin sensor
        domain: template
        input:
          trigger_bin_tomorrow:
          trigger_bin_today:
          trigger_presence:
          trigger_vibration:
          sensor_bin_today:
          sensor_bin_tomorrow:
          sensor_bin_presence:
      trigger: 
        - triggers: !input trigger_bin_tomorrow
        - triggers: !input trigger_bin_today
        - triggers: !input trigger_presence
        - triggers: !input trigger_vibration
        - triggers:
          - trigger: event
            event_type: mobile_app_notification_action
            event_data:
              action: bins_are_out
            alias: Bins Out Phone Response
          - trigger: state
            entity_id:
              - sensor.bins_combined_any
            to: "On Street"
            for:
              minutes: 10
            alias: Any Bin Put Out
      variables:
        input_sensor_bin_today: !input sensor_bin_today
        input_sensor_bin_tomorrow: !input sensor_bin_tomorrow
        input_sensor_bin_presence: !input sensor_bin_presence
      sensor:
        state: >
          {% if trigger.alias == "Presence" and states(input_sensor_bin_presence) == "off" and (states(input_sensor_bin_today) == "on" or states(input_sensor_bin_tomorrow) == "on") %}
            On Street
          {% elif trigger.alias == "Bin Today" and states(input_sensor_bin_today) == "on" and states(input_sensor_bin_presence) == "off" %}
            On Street
          {% elif trigger.alias == "Presence" and states(input_sensor_bin_presence) == "on" %}
            Home
          {% elif trigger.alias == "Any Bin Put Out" and this.state == "Put Bin Out" %}
            Home
          {% elif trigger.alias == "Bins Out Phone Response" and this.state == "Put Bin Out" %}
            Home
          {% elif trigger.alias == "Bin Today" and states(input_sensor_bin_today) == "off" and this.state == "Put Bin Out" %}
            Home
          {% elif trigger.alias == "Bin Tomorrow" and states(input_sensor_bin_tomorrow) == "on" and this.state == "Home" %}
            Put Bin Out
          {% elif trigger.alias == "Vibration" and this.state == "On Street" and states(input_sensor_bin_today) == "on" %}
            Emptied
          {% else %}
            {{ this.state }}
          {% endif %}

[[Link to code|https://github.com/merceroz/Beacons_and_bins/blob/main/blueprints/template/bin_sensor.yaml]]

With each sensor created as follows.

      template:
        - name: Bin Red
          unique_id: "6413581652661"
          use_blueprint:
            path: bin_sensor.yaml
            input:
              trigger_bin_tomorrow:
                - trigger: state
                  entity_id:
                    - binary_sensor.bin_tomorrow_red
                  alias: Bin Tomorrow
              trigger_bin_today:
                - trigger: state
                  entity_id:
                    - binary_sensor.bin_today_red
                  alias: Bin Today
              trigger_presence:
                - trigger: state
                  entity_id:
                    - binary_sensor.beacon_presence_red
                  alias: Presence
              trigger_vibration:
                - trigger: state
                  entity_id:
                    - binary_sensor.beacon_vibration_red
                  to: "on"
                  alias: Vibration
              sensor_bin_today: binary_sensor.bin_today_red
              sensor_bin_tomorrow: binary_sensor.bin_tomorrow_red
              sensor_bin_presence: binary_sensor.beacon_presence_red

[[Link to code|https://github.com/merceroz/Beacons_and_bins/blob/main/packages/bins.yaml#L140-L168]]

State changes are triggered by
1. The bin day tomorrow sensor
1. The bin day today sensor
1. The beacon presence sensor
1. The beacon vibration sensor
1. The bin night alerts process terminating
1. Any bin being on the street for 10 minutes

The logic has evolved over time to include edge cases that exposed flaws in the initial logic.

We also need to create the required aggregate sensors
* Bins combined ALL – this is a lagging sensor – eg all bins have to be On Street until this changes to On Street
* Bins combined ANY – this is a leading sensor – eg once one bin changes to be On Street this change to On Street

      template:
        - trigger:
          - trigger: state
            entity_id: 
              - sensor.bin_red
              - sensor.bin_yellow
              - sensor.bin_green_1
              - sensor.bin_green_2
              - sensor.bin_testx234
              - sensor.bin_testx567
          sensor:
            - name: Bins Combined All
              unique_id: "6303194442918"
              # This is used to trigger the automations - this is a lagging sensor
              # NOTE senor name CANNOT be bin_ otherwise it's self referential!
              # if ALL bins Home --> Home
              # if ANY bins Put Bin Out --> Put Bins Out
              # if ALL bins On Street --> On Street
              # if ALL bins Emptied --> Emptied
              state: >
                {% set state_list_unique = states.sensor
                    | selectattr('entity_id', 'search', '^sensor\.bin_')
                    | map(attribute='state')
                    | unique
                    | list 
                    | sort %}
                {% if state_list_unique == ['Home'] %}
                Home
                {% elif 'Put Bin Out' in state_list_unique %}
                Put Bin Out
                {% elif 'On Street' in state_list_unique and 'Put Bin Out' not in state_list_unique %}
                On Street
                {% elif 'Emptied' in state_list_unique and 'On Street' not in state_list_unique %}
                Emptied
                {% endif %}
        - trigger:
          - trigger: state
            entity_id: 
              - sensor.bin_red
              - sensor.bin_yellow
              - sensor.bin_green_1
              - sensor.bin_green_2
              - sensor.bin_testx234
              - sensor.bin_testx567
          sensor:
            - name: Bins Combined Any
              unique_id: "4578009249103"
              # This is used within the bin sensor - this is a leading sensor
              # NOTE senor name CANNOT be bin_ otherwise it's self referential!
              # if ALL bins Home --> Home
              # if ANY bins Put Bin Out --> Put Bins Out
              # if ANY bins On Street --> On Street
              # if ANY bins Emptied --> Emptied
              state: >
                {% set state_list_unique = states.sensor
                    | selectattr('entity_id', 'search', '^sensor\.bin_')
                    | map(attribute='state')
                    | unique
                    | list 
                    | sort %}
                {% if state_list_unique == ['Home'] %}
                Home
                {% elif 'Emptied' in state_list_unique %}
                Emptied
                {% elif 'On Street' in state_list_unique %}
                On Street
                {% elif 'Put Bin Out' in state_list_unique %}
                Put Bin Out
                {% endif %}

[[Link to code|https://github.com/merceroz/Beacons_and_bins/blob/main/packages/bins.yaml#L256-L323]]

A large amount of testing was needed to get the logic correct.  And whilst you can walk the bins up and down the driveway to test the home assistant logic this gets pretty old, pretty fast.  A better approach is to mock out the calendar and beacon sensors and create one or more test bins.

      input_boolean:
        #Test sensors
        bin_tomorrow_test234:
          name: Bin Tomorrow Testx234
        bin_today_test234:
          name: Bin Today Testx234
        beacon_presence_test234:
          name: Beacon Presence Testx234
        beacon_vibration_test234:
          name: Beacon Vibration Testx234
        bin_tomorrow_test567:
          name: Bin Tomorrow Testx567
        bin_today_test567:
          name: Bin Today Testx567
        beacon_presence_test567:
          name: Beacon Presence Testx567
        beacon_vibration_test567:
          name: Beacon Vibration Testx567
     
      template: 
        - name: Bin Testx234
          unique_id: "3039546570264"  
          use_blueprint:
            path: bin_sensor.yaml
            input:
              trigger_bin_tomorrow:
                - trigger: state
                  entity_id:
                    - input_boolean.bin_tomorrow_test234
                  alias: Bin Tomorrow
              trigger_bin_today:
                - trigger: state
                  entity_id:
                    - input_boolean.bin_today_test234
                  alias: Bin Today
              trigger_presence:
                - trigger: state
                  entity_id:
                    - input_boolean.beacon_presence_test234
                  alias: Presence
              trigger_vibration:
                - trigger: state
                  entity_id:
                    - input_boolean.beacon_vibration_test234
                  to: "on"
                  alias: Vibration
              sensor_bin_today: input_boolean.bin_today_test234
              sensor_bin_tomorrow: input_boolean.bin_tomorrow_test234
              sensor_bin_presence: input_boolean.beacon_presence_test234

[[Link to code|https://github.com/merceroz/Beacons_and_bins/blob/main/packages/bins.yaml#L11-L27]]

[[Link to code|https://github.com/merceroz/Beacons_and_bins/blob/main/packages/bins.yaml#L82-L110]]

We can add all of these to a dashboard and then walk through different scenarios by toggling the values of our mock sensors, updating the bin blueprint and other automation as we go until we get the expected behaviour.

<img width="1022" height="674" alt="image" src="https://github.com/user-attachments/assets/e2d9f035-9722-4166-adcd-36a19296866f" />
