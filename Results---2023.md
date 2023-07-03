## Datasets 

* 2023-06-21 - one video file divided into train, val, test 
* 2023-07-02 - two videos, one into train, the second one divided into val and test in half


## Metrics 

### Metrics Summary 

| Exp Name          | Dataset Name | Images | Precision | Recall | mAP50 | mAP50-95 | 
|:-----------------:|:------------:|:------:|:---------:|:------:|:-----:|:--------:|
| train-2023-06-214 | 2023-06-21   | 466    | 0.989     | 0.973  | 0.987 | 0.879    | 
| train-2023-07-022 | 2023-07-02   | 2136   | 0.62      | 0.568  | 0.593 | 0.369    |



### Metrics:: 2023-06-21

* Dataset Name: 2023-06-21

* Model Name: train-2023-06-214 

| Class       | Images | Instances | Precision | Recall | mAP50 | mAP50-95 | 
|:-----------:|:------:|:---------:|:---------:|:------:|:-----:|:--------:|
| all         | 466    | 1793      | 0.989     | 0.973  | 0.987 | 0.879    |
| solid_white | 466    | 1244      | 0.994     | 0.961  | 0.993 | 0.929    |
| break_white | 466    | 442       | 0.978     | 0.957  | 0.973 | 0.793    |
| zebra       | 466    | 107       | 0.996     | 1.0    | 0.995 | 0.914    |

| Metrics  | Train Loss | 
|:--------:|:----------:|
| ![metrics](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/2b18dfae-b8e8-4a45-9a1f-bcf93b3909ae) | ![train](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/a14d1d56-1d80-4257-8821-7f017925a511) |

| Valid Loss  | Learning Rate | 
|:-----------:|:-------------:|
| ![val](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/142400cb-cb59-4bec-b086-5a3659eb81a7) | ![lr](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/0051d492-0a7f-43c4-b5a5-5c8b37bdd911) |

| F1 Curve   | Precision Curve | 
|:----------:|:---------------:|
| ![F1_curve](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/7244f6a4-af19-45b5-8029-9ea7b0cdbe11) | ![P_curve](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/a24ccbb6-c6a3-4d4a-a0f6-d15007f174d8) | 

| PR Curve   | Recall Curve | 
|:----------:|:------------:|
| ![PR_curve](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/a6a41972-d9ba-4a3e-a754-41bdbd2187b1) | ![R_curve](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/1c7d5615-d86b-4213-a720-7a622e8d2704) | 


### Metrics:: 2023-07-02

* Dataset Name: 2023-07-02

* Model Name: train-2023-07-022

| Class       | Images | Instances | Precision | Recall | mAP50 | mAP50-95 | 
|:-----------:|:------:|:---------:|:---------:|:------:|:-----:|:--------:|
| all         | 2136   | 7843      | 0.62      | 0.568  | 0.595 | 0.369    |
| solid_white | 2136   | 5480      | 0.958     | 0.845  | 0.931 | 0.673    |
| break_white | 2136   | 1582      | 0.744     | 0.721  | 0.758 | 0.412    |
| zebra       | 2136   | 781       | 0.158     | 0.138  | 0.148 | 0.098    |

| Metrics  | Train Loss | 
|:--------:|:----------:|
| ![metrics](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/2d655bd5-da79-4a59-ba78-b57da2a2d313) | ![train](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/9e97cc9d-dd2e-43d4-903e-3f835652c4fa) |

| Valid Loss  | Learning Rate | 
|:-----------:|:-------------:|
| ![val](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/7940eecb-6240-4be0-97ff-277aabbd7c80) | ![lr](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/e7322614-3525-4cac-a429-9773ea4d7471)

| F1 Curve   | Precision Curve | 
|:----------:|:---------------:|
| ![F1_curve](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/7dae18e0-d287-4e7d-b567-94c9be968f0c) | ![P_curve](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/08d13803-1e07-40c6-aac5-664c17842a63) |

| PR Curve   | Recall Curve | 
|:----------:|:------------:|
| ![PR_curve](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/3e45d1b9-7814-4b68-9a3d-a8d11630cbde) | ![R_curve](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/9a93c632-42e1-4ae3-afde-06adba2f114d) |


