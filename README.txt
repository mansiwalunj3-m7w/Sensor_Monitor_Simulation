
SWYNEX EMBEDDED SYSTEMS INTERNSHIP
TASK 2: SIMULATE FIRMWARE

Project: Sensor Monitor (Simulated)

Description:
This Python program simulates sensor reading and threshold-state logic.

Input:
Practice CSV and Mock JSON files.

Fields:
sample_id, timestamp, sensor, value, threshold, status

Logic:
Value >= threshold -> ALERT
Value < threshold -> NORMAL
Missing or invalid input -> INVALID

Constraint:
Negative sensor values and thresholds are rejected.

Assumptions:
Threshold comparison is a documented project assumption.
Original status values are preserved.
Input records represent fictional practice data.

Limitations:
This is a software simulation, not physical microcontroller
firmware. No real sensors or hardware are connected.

Output:
simulator_output.csv
validation_results.csv
