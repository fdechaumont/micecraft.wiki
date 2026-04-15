TODO

<body>
<!--StartFragment-->
init_hardware | gate init
-- | --
init_room | touchscreen & waterpump init
init_sensors | room sensor init
warning | various guard checks (sometimes combined with sub-tags)
check_in_failed | sub-tag of warning, no animal in room
trial_result | touchscreen touch outcome (SUCCESS/FAIL)
trial_outcome | animal trial recorded
side_choosing | left/right side choice
reward_picking | reward picked or not
reward_delivery | reward delivered
reward_flushing | reward flushed on clear
phase_completion | animal completes a phase
room_state | room state changes (CLEAR, INITIAL, EXIT, SUCCESS, FAIL, TRIAL)
animal_in | animal enters room
animal_out | animal exits room
animal_progression | criteria progression on exit
gate_listener | gate event processing
gate_expected_weight | gate weight set
touchscreen_display | images shown on touchscreen
touchscreen_random_display | random side image display
touch_simulation | simulated touchscreen event
rfid_registration | new RFID registered
ts_image_attribution | auto image assigned to animal
user_ts_image_attribution | manual image assigned
user_phase_attribution | manual phase assigned
animals_loading | animals loaded from save
animals_data_saving | animals data saved

<!--EndFragment-->
</body>