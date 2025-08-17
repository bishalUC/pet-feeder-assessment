# Step: Describe Data

### Data Input/Output Table

| Input Type           | Description                  | Sample Values       | Data Type        | Operational Constraints |
| -------------------- | ---------------------------- | ------------------- | ---------------- | ----------------------- |
| Current Time         | Real-time clock reading      | 08:00, 18:00, 14:30 | Time (HH:MM)     | 24-hour format          |
| Feeding Schedule     | Programmed feeding times     | [08:00, 18:00]      | Array of Time    | Max 4 times per day     |
| Food Container Level | Percentage of food remaining | 85%, 25%, 5%        | Integer (0-100%) | Alert when <10%         |
| Bowl Weight          | Weight of food in bowl       | 0g, 150g, 300g      | Integer (grams)  | Range: 0-500g           |
| Portion Size         | Amount to dispense           | 150g, 200g, 100g    | Integer (grams)  | Range: 50-300g          |

| Output Type       | Description           | Sample Values             | Data Type         | Operational Constraints |
| ----------------- | --------------------- | ------------------------- | ----------------- | ----------------------- |
| Motor Rotation    | Servo motor angle     | 0°, 90°, 180°             | Integer (degrees) | 0-180° range            |
| Dispense Duration | Motor operation time  | 2s, 3s, 5s                | Integer (seconds) | 1-10 seconds            |
| Alert Status      | System alert level    | Normal, Warning, Critical | String            | 3 severity levels       |
| LED Indicator     | Visual status display | Green, Yellow, Red        | Color             | Normal/Warning/Error    |
| Buzzer Signal     | Audio alert pattern   | Off, Beep, Continuous     | String            | Staff notification      |

#### Sample Operational Parameters

- Normal Feeding Window: ±15 minutes from scheduled time
- Consumption Check Delay: 10 minutes after dispensing
- Low Food Alert Threshold: <10% container capacity
- No Consumption Alert: If bowl weight unchanged after 15 minutes
- System Check Interval: Every 5 minutes during active hours
