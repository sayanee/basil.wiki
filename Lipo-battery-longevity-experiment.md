Monitoring on [website](http://basil.sayan.ee/)

**Calculate theoretical value**

- **20 seconds**: Sleep duration
- **5 seconds**: Wake up duration to do analog reading and publishing
- **2000mAh**: Battery's capacity

`((20 seconds * 0.07mA) + (5 seconds * 80mA))/ (20 seconds + 5 seconds) = 16mA`

`Battery capacity 2000mAh / 16mA = 125 hours = 5.2 days`

| Battery Capacity (mAh) | Sleep | Start | End | Theory value | Experiment value
| ------------- | ------------- |  ------------- | ------------- | ------------- | ------------- | 
| 2000 | 20s | **Date:** 10 March 6:12pm<br>**Voltage:** 4.08V<br>**State of Charge:** 87%  | **Date:** 13 March 3:14am<br>**Voltage:** 3V<br>**State of Charge:** 0%  | 5.2 days | 2.5 days |
| 2000 | 1 hour | **Date:** 13 March 10pm<br>**Voltage:** 4.2V<br>**State of Charge:** 99.1%  | **Date:** 3 April 7pm<br>**Voltage:** 3.6V<br>**State of Charge:** 5.9% | 15.4 months | 1 month *Intermittently it was woken up for debugging as well* |
| 1200 | 4 hours | **Date:** 3 April 8pm<br>**Voltage:** 4.2V<br>**State of Charge:** 99.6%  |  | 17 months |  |



