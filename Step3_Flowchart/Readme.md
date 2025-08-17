# Step 3: Flowchart

### Algorithm Logic Description

####

The automated pet feeder follows a continuous monitoring cycle with time-based triggers:

1.  Initialization: System starts, loads feeding schedule, checks all sensors
2.  Continuous Monitoring: Check current time against feeding schedule every minute
3.  Feeding Process: When scheduled time matches current time, execute feeding sequence
4.  Consumption Monitoring: After dispensing, monitor bowl weight for consumption
5.  Alert Management: Generate appropriate alerts based on system status
6.  Error Handling: Handle edge cases like empty container or sensor failures

#### Decision Points

####

- Is it feeding time? Compare current time with programmed schedule
- Is a food container sufficient? Check if enough food for planned portion
- Has food been dispensed? Verify bowl weight increased after motor operation
- Has a pet consumed food? Check if bowl weight decreased within monitoring window
- Are there system errors? Validate all sensors and components functioning

## Flowchart

![Flowchart Diagram](../_assets/flowchart.png)
