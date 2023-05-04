# Functional Clustering 
![WhatsApp Image 2023-05-04 at 20 08 36](https://user-images.githubusercontent.com/130496880/236281981-c54e75db-daf2-4333-bbb2-9d95c56528fc.jpg)




## Subsystem Unit
|Sl.No|Subsystem|
|----|----------|
|1   |Ball Holder Unit|
|2   |Sensor Unit|
|3   | Indication Unit|
|4   |Drawing Unit|


### Interaction Details 
|Ball Holder Unit|Sensor Unit|Indication Unit|Drawing Unit|
|----------------|-----------|----------------|-----------|
|Spatial|-|-|Yes|
|Data |No|Yes|-|
|Material|Yes|No|Yes|

|Sensor Unit|Ball Holder Unit|Indication Unit|Drawing Unit|
|-----------|----------------|--------------|------------|
|Spatial|No|Yes|Yes|
|Data |-|No|No|
|Material|No|-|Yes|

|Indication Unit|Ball Holder Unit|Sensor Unit|Drawing Unit|
|---------------|----------------|----------|-------------|
|Spatial|No|No|No|
|Data|Yes|No|Yes|
|Material|No|No|No|

|Drawing Unit|Ball Holder Unit|Sensor Unit|Indication Unit|
|------------|----------------|-----------|---------------|
|Spatial|Yes|No|No|
|Data |No|No|Yes|
|Material|Yes|Yes|No|
