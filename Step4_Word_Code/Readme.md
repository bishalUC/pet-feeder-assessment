# Step 4: Word Coding

### SYSTEM INITIALIZATION:

1\. Load feeding schedule from memory \[feeding_times = \[08:00, 18:00\]\]

2\. Initialize sensor readings \[container_level, bowl_weight, current_time\]

3\. Set system status to READY \[status = "READY"\]

4\. Display initialization complete \[LED = GREEN\]

MAIN CONTROL LOOP (Execute every 60 seconds):

5\. Get current system time \[current_time = read_clock()\]

6\. Check container food level \[container_level = read_food_sensor()\]

7\. IF container_level < 10% THEN

a. Set alert status \[alert_status = "LOW_FOOD"\]

b. Activate warning indicator \[LED = YELLOW, BUZZER = BEEP\]

c. Log event \[log_entry = "Low food alert at " + current_time\]

FEEDING TIME CHECK:

8\. FOR each scheduled_time in feeding_times:

a. IF current_time matches scheduled_time (±5 minutes) THEN

i. Check if feeding already completed \[check_feeding_log\]

ii. IF not completed THEN execute FEEDING_SEQUENCE

FEEDING_SEQUENCE:

9\. Record pre-feeding bowl weight \[initial_weight = read_bowl_sensor()\]

10\. Calculate portion size \[portion = get_portion_size()\]

11\. IF container_level sufficient for portion THEN

a. Activate dispensing motor \[servo_angle = calculate_dispense_angle(portion)\]

b. Run motor for calculated duration \[motor_duration = portion / dispense_rate\]

c. Wait for dispensing completion \[delay(motor_duration)\]

d. Record post-dispensing weight \[post_dispense_weight = read_bowl_sensor()\]

CONSUMPTION MONITORING:

12\. Wait monitoring period \[delay(10 minutes)\]

13\. Check bowl weight \[current_bowl_weight = read_bowl_sensor()\]

14\. Calculate consumption \[food_consumed = post_dispense_weight - current_bowl_weight\]

15\. IF food_consumed < (portion × 0.5) THEN

a. Set consumption alert \[alert_status = "FOOD_NOT_EATEN"\]

b. Activate alert system \[LED = RED, BUZZER = CONTINUOUS\]

c. Log consumption issue \[log_entry = "Low consumption alert"\]

ERROR HANDLING:

16\. IF sensor_reading = ERROR THEN

a. Set system status \[status = "SENSOR_ERROR"\]

b. Activate maintenance alert \[LED = RED, BUZZER = PATTERN\]

c. Log error details \[error_log = sensor_type + " failure"\]

17\. IF motor_operation = FAILED THEN

a. Retry operation \[attempt_counter++\]

b. IF attempt_counter > 3 THEN

i. Set system status \[status = "MOTOR_ERROR"\]

ii. Alert maintenance required \[maintenance_alert = TRUE\]

STATUS REPORTING:

18\. Update system display \[display_current_status()\]

19\. Log system state \[hourly_log = time + status + sensor_readings\]

20\. Return to step 5 \[continue_main_loop()\]
