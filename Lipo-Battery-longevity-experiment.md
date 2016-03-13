Monitoring on [website](http://basil.sayan.ee/)

**Calculate theoretical value**

- **20 seconds**: Sleep duration
- **5 seconds**: Wake up duration to do analog reading and publishing
- **2000mAh**: Battery's capacity

`((20 seconds * 0.07mA) + (5 seconds * 80mA))/ (20 seconds + 5 seconds) = 16mA`

`Battery capacity 2000mAh / 16mA = 125 hours = 5.2 days`

| Sleep duration (sec)  | Start | End | Theory value | Experiment value
| ------------- | ------------- |  ------------- | ------------- | ------------- | 
| 20  | **Date:** 10 March 6:12pm<br>**Voltage:** 4.08V<br>**State of Charge:** 87%  | **Date:** 13 March 3:14am<br>**Voltage:** 3V<br>**State of Charge:** 0%  | 5.2 days | 2.5 days |
| 3600 (1 hour)  | **Date:** 13 March 5pm<br>**Voltage:** 4.2V<br>**State of Charge:** 98.3%  | 15.4 months  |  | |



