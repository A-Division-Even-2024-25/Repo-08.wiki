# Assigning weightage to the objectives
|Objectives|Weights|
|----------|-------|
|Durabilty|7|
|Sizing|7|
|Indication|3|
|Stability|9|
|Accuracy|6|
|Safety|9|
|Transversing an inclined rope|9|
|Ease of use|6|

# Pugh Chart
|Design Objectives|Weights|Design 1|Design 2|Design 3|Design 4|
|-----------------|-------|--------|--------|--------|--------|
|Durabilty|7|++|Datum|0|++|
|Sizing|7|+|Datum|0|++|
|Indication|3|0|Datum|0|0|
|Stability|9|++|Datum|+|++|
|Accuracy|6|0|Datum|0|+|
|Safety|9|++|Datum|+|++|
|Transversing an inclined rope|9|+|Datum|+|+|
## Design 1
![design 1](https://github.com/user-attachments/assets/0e175d09-bf51-4ba2-bac1-150506e95002)
## Design 2
![design 2](https://github.com/user-attachments/assets/58c04e0f-8c9e-4db0-b2d8-e474af066ab6)
## Design 3
![design 3](https://github.com/user-attachments/assets/9b0dbb7c-5181-45b0-a2c4-0bab651820d9)
## Design 4
![design 4](https://github.com/user-attachments/assets/49422f45-dfd8-4b19-98d8-d9afa7beea48)

# Justification for the scores given
|Design No|Objective|Score Allocated|Justification for the score|
|---------|---------|---------------|---------------------------|
|1|Safety|2|It is compact and always holds good  with  the rope|
||Ease of use|-1|It is not easy to use as the design is more complicated|
||Installation|0|Bot can be placed on the rope|
||Durability|2|It's dependent on simple mechanics hence, probability of malfunctioning is less|
||Stability|1|It will be stable throughout the movement of the bot and the load is also carried properly|
|2|Safety|Datum|
||Ease of use|Datum|
||Installation|Datum|
||Durability|Datum|
||Stability|Datum
|3|Safety|1|Chances are there ,that it bounces off the rope|
||Ease of use|0|Usage is similar to that of Datum|
||Installation|0|Uses same mechanisum as Datum ,just palcing over the bot|
||Durability|0|Uses same material|
||Stability|1|Uses 2 ropes and the bot is broder than Datum|
|4|Safety|2|This design ensures that it is strong enough to handle weight|
||Ease of use|1|Robot can be deployed more quickly and efficiently allowing it to complete task faster|
||Installation|-1|Need to position the bot on the rope given space between wheels and bot is less|
||Durability|2|Its probabilty of malfunctioning is less and it can hold good for many days|
||Stability|2|This design is stable and balances the load|

# Product Architecture
## Functional Clustering 
![Screenshot 2025-03-25 214631](https://github.com/user-attachments/assets/519951cd-8bb6-4d12-81d7-771dc882930b)

## Subsystem list
|Sl No|Subsystem|
|-----|---------|
|1|Dropping and loading mechanism|
|2|Gears and gripping mechanism(compound train mechanism)|
|3|Object detection and movement mechanism|

## Interaction details
|Subsystem 1|Subsystem 2|Subsystem 3|
|-----------|-----------|-----------|
|Spatial|No|No|
|Data|No|Yes|
|Material|Yes|Yes|

Subsystem 2|Subsystem 1|Subsystem 3|
|-----------|-----------|-----------|
|Spatial|No|Yes|
|Data|No|No|
|Material|Yes|No|

Subsystem 3|Subsystem 1|Subsystem 2|
|-----------|-----------|-----------|
|Spatial|Yes|No|
|Data|No|Yes|
|Material|No|Yes|