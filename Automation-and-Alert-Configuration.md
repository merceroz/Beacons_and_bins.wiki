The reason we’ve done all this is to get alerts to remind us to put the bins out.  So let’s set that up.

I’m using notify groups in the code below.  My set up is [[here|https://github.com/merceroz/Beacons_and_bins/blob/main/configuration.yaml#L9-L25]]. Feel free to use any approach for notification you like!

We first set up two helper toggles / input Booleans to help control the logic.

      input_boolean:
        #Allows you to turn the notifications off - eg when on holiday
        send_bin_notifications:
          name: Send Bin Notifications
          icon: mdi:cellphone-text
        #When set to true the alert runs - with it's recurring messages
        #When set back to false the alert stops
        run_the_it_is_bin_night_alert:
          name: Run the it is bin night alert
          icon: mdi:alert-box-outline

[[Link to code|https://github.com/merceroz/Beacons_and_bins/blob/main/packages/bins.yaml#L1-L10]]

The first allows the automation and notifications to be turned off, for example when you are away from home.

The second controls whether the alert is running or not.  Home assistant alerts are perfect for what I wanted, but don’t seem much loved or well used.

Alerts have the following properties.
* Are controlled by the state of a sensor / entity – in our case our input Boolean.  When the state is ‘on’ the alert runs, and when the state is ‘off’ the alert stops.
* They have an alert message which supports templating.
* They also have an optional done message.
* They support repeating time patterns for alerting.
* They allow user responses.
* And you can trigger actions based on the user response.

      #the alert
      #runs based when input_boolean.run_the_it_is_bin_night_alert is true
      alert:
        bin_night:
          name: Put the bins out
          title: Put the bins out
          message: >
            {% set bins_to_put_out = states.sensor
            | selectattr('entity_id', 'search', '^sensor\.bin_')
            | selectattr('state', 'equalto', 'Put Bin Out')
            | map(attribute='attributes.friendly_name')
            | map('replace', 'Bin ', '')
            | list %}
            {% if bins_to_put_out | count > 0 %}
            {{ 'The ' + (bins_to_put_out[:-1] | join(', ') ~ ' and ' ~ bins_to_put_out[-1] + ' bins need' if bins_to_put_out | length > 1  
            else bins_to_put_out[0] + ' bin needs') + ' to be put out' }}
            {% else %}
            No bins need putting out
            {% endif %}
          done_message: >
            {% set bins_on_street = states.sensor
            | selectattr('entity_id', 'search', '^sensor\.bin_')
            | selectattr('state', 'equalto', 'On Street')
            | map(attribute='attributes.friendly_name')
            | map('replace', 'Bin ', '')
            | list %}
            {% if bins_on_street | count > 0 %}
            {{ 'The ' + (bins_on_street[:-1] | join(', ') ~ ' and ' ~ bins_on_street[-1] + ' bins are' if bins_on_street | length > 1 
            else bins_on_street[0] + ' bin is') + ' on the street' }}
            {% else %}
            No bins are on the street
            {% endif %}
          entity_id: input_boolean.run_the_it_is_bin_night_alert
          state: "on"
          repeat:
            - 30
            - 30
            - 15
            - 15
            - 15
            - 15
            - 10
          can_acknowledge: true
          skip_first: false
          data:
            actions:
              - action: bins_are_out
                title: The bins are out
                icon: sfsymbols:trash
          notifiers:
            - all_phones

[[Link to code|https://github.com/merceroz/Beacons_and_bins/blob/main/packages/bins.yaml#L333-L383]]

NOTE – part of alerts being not well loved, is that when you update the alert yaml the only consistent way to get home assistant to implement the changes is to completely restart home assistant.  Reloading the yaml without a full restart doesn’t work.

We have four automations
* Start the bin night alerts
   * Trigger at a chosen time of day
   * If any bin has state ‘Put bin out’ trigger the alert by setting the associated input Boolean to on
   * Else, if all the bins are ‘On Street’ send a notification that the bins are out
* End the bin night alerts
   * Triggered by all bins having the state ‘On Street’, or
   * By a user action stating they’ve put the bins out
   * This ends the alert, causing it to send the done message
* Notification when a bin is emptied
* Reminder to bring the bins in once they are emptied

      automation:
        - id: "9196338118396"
          alias: Bins - bin night alerts - trigger the alert
          description: ""
          triggers:
            - trigger: time
              at: "16:00:00"
          conditions:
            - condition: state
              entity_id: input_boolean.send_bin_notifications
              state: "on"
          actions:
            - choose:
                - conditions:
                    - condition: state
                      entity_id: sensor.bins_combined_all
                      state: Put Bin Out
                  sequence:
                    # trigger the alert
                    - action: input_boolean.turn_on
                      target:
                        entity_id: input_boolean.run_the_it_is_bin_night_alert
                - conditions:
                    - condition: state
                      entity_id: sensor.bins_combined_all
                      state: On Street
                  sequence:
                    # send a notification that the bins are out without triggering the alert
                    - action: notify.all_phones
                      data:
                        message: > 
                          {% set bins_on_street = states.sensor
                          | selectattr('entity_id', 'search', '^sensor\.bin_')
                          | selectattr('state', 'equalto', 'On Street')
                          | map(attribute='attributes.friendly_name')
                          | map('replace', 'Bin ', '')
                          | list %}
                          {% if bins_on_street | count > 0 %}
                          {{ 'The ' + (bins_on_street[:-1] | join(', ') ~ ' and ' ~ bins_on_street[-1] + ' bins are' if bins_on_street | length > 1 
                          else bins_on_street[0] + ' bin is') + ' on the street' }}
                          {% else %}
                          No bins are on the street
                          {% endif %}
          mode: single
        - id: "8152268063551"
          alias: Bins - bin night alerts - end the alert
          description: ""
          triggers:
            - trigger: state
              entity_id: sensor.bins_combined_all
              to: "On Street"
            - trigger: event
              event_type: mobile_app_notification_action
              event_data:
                action: bins_are_out
          conditions:
            - condition: and
              conditions:
              - condition: state
                entity_id: input_boolean.run_the_it_is_bin_night_alert
                state: "on"
              - condition: state
                entity_id: input_boolean.send_bin_notifications
                state: "on"
          actions:
            - action: input_boolean.turn_off
              target:
                entity_id: input_boolean.run_the_it_is_bin_night_alert
          mode: single
        - id: "1150949413824"
          alias: Bins - notify when a bin is emptied
          mode: single
          triggers:
            - trigger: state
              entity_id: 
                - sensor.bin_red
                - sensor.bin_yellow
                - sensor.bin_green_1
                - sensor.bin_green_2
                - sensor.bin_testx234
                - sensor.bin_testx567
              to: "Emptied"
          conditions:
            - condition: state
              entity_id: input_boolean.send_bin_notifications
              state: "on"
          actions:
            - action: notify.all_phones
              data:
                message: >
                  The {{ trigger.to_state.name | replace ('Bin ', '') }} bin has been emptied
        - id: "9887542184902"
          alias: Bins - reminder to bring the bins in
          mode: single
          triggers:
            - trigger: time
              at: "18:00:00"
          conditions:
            - condition: and
              conditions:
              - condition: state
                entity_id: sensor.bins_combined_all
                state: "Emptied"
              - condition: state
                entity_id: input_boolean.send_bin_notifications
                state: "on"
          actions:
            - action: notify.all_phones
              data:
                message: >
                  {% set bins_to_bring_in = states.sensor
                  | selectattr('entity_id', 'search', '^sensor\.bin_')
                  | selectattr('state', 'equalto', 'Emptied')
                  | map(attribute='attributes.friendly_name')
                  | map('replace', 'Bin ', '')
                  | list %}
                  {% if bins_to_bring_in | count > 0 %}
                  {{ 'The ' + (bins_to_bring_in[:-1] | join(', ') ~ ' and ' ~ bins_to_bring_in[-1] + ' bins need' if bins_to_bring_in | length > 1 
                  else bins_to_bring_in[0] + ' bin needs') + ' bringing in' }}
                  {% else %}
                  No bins need bringing in
                  {% endif %}

[[Link to code|https://github.com/merceroz/Beacons_and_bins/blob/main/packages/bins.yaml#L384-L505]]

And that’s it.  Never miss bin day again.
