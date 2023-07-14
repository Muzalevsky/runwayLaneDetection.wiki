## Datasets 

* 2023-06-21 - one video file divided into train, val, test 
* 2023-07-02 - two videos, one into train, the second one divided into val and test in half
* 2023-07-03 - three videos 
* 2023-07-04 - 4 videos 
* 2023-07-05 - the same as 2023-07-04, but without 'zebra' labels 
* 2023-07-10 - 5 videos, one - auto-annotated by the previous model, without zebra 


## Metrics 

### Test Metrics Summary 

| Exp Name          | Dataset Name | Images | Precision | Recall | mAP50 | mAP50-95 | 
|:-----------------:|:------------:|:------:|:---------:|:------:|:-----:|:--------:|
| train-2023-06-214 | 2023-06-21   | 466    | 0.989     | 0.973  | 0.987 | 0.879    | 
| train-2023-07-022 | 2023-07-02   | 2136   | 0.62      | 0.568  | 0.593 | 0.369    |
| train-2023-07-034 | 2023-07-03   | 2136   | 0.81      | 0.624  | 0.686 | 0.428    |
| train-2023-07-04  | 2023-07-04   | 2136   | 0.8       | 0.621  | 0.65  | 0.417    | 
| train-2023-07-05  | 2023-07-05   | 1952   | 0.862     | 0.861  | 0.884 | 0.602    |
| train-2023-07-10  | 2023-07-10   | 1952   | 0.855     | 0.855  | 0.879 | 0.606    |

* The total number of background frames: 7036

| Exp Name          | Dataset Name | Images | FP   | FP (%) | 
|:-----------------:|:------------:|:------:|:----:|:------:|
| train-2023-07-05  | 2023-07-05   | 7036   | 759  | 11%    |
| train-2023-07-10  | 2023-07-10   | 7036   | 206  | 3%     |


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


### Metrics:: 2023-07-03

* Dataset Name: 2023-07-03

* Model Name: train-2023-07-034

| Class       | Images | Instances | Precision | Recall | mAP50 | mAP50-95 | 
|:-----------:|:------:|:---------:|:---------:|:------:|:-----:|:--------:|
| all         | 2136   | 7843      | 0.81      | 0.624  | 0.686 | 0.428    |
| solid_white | 2136   | 5480      | 0.955     | 0.857  | 0.934 | 0.696    |
| break_white | 2136   | 1582      | 0.757     | 0.845  | 0.808 | 0.485    |
| zebra       | 2136   | 781       | 0.717     | 0.17   | 0.316 | 0.104    |

| Metrics  | Train Loss | 
|:--------:|:----------:|
| ![metrics](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/e8ab8186-e9f6-4252-bbbe-1245dc64a702) | ![train](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/cbb0bdf3-8eb4-45b4-be01-9ab73fbc73b1) |

| Valid Loss  | Learning Rate | 
|:-----------:|:-------------:|
| ![val](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/b01da65c-e825-4f13-b444-b45e73ca7c32) | ![lr](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/503f74bb-8d6d-468e-851d-20e15b6fdb1e) |

| F1 Curve   | Precision Curve | 
|:----------:|:---------------:|
| ![F1_curve](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/1fe9346b-57d8-4f15-a427-63d8645c7420) | ![P_curve](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/39f5d7c9-36ff-4eeb-80c9-e54a8af6514e) |

| PR Curve   | Recall Curve | 
|:----------:|:------------:|
| ![PR_curve](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/44c30542-ad6c-4cf5-bad2-ede56c225208) | ![R_curve](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/734ffe80-cf9d-4b97-b68f-82069e98e9c5) |

### Metrics:: 2023-07-04

* Dataset Name: 2023-07-04

* Model Name: train-2023-07-04

| Class       | Images | Instances | Precision | Recall | mAP50 | mAP50-95 | 
|:-----------:|:------:|:---------:|:---------:|:------:|:-----:|:--------:|
| all         | 2136   | 7843      | 0.8       | 0.621  | 0.65  | 0.417    |
| solid_white | 2136   | 5480      | 0.932     | 0.823  | 0.899 | 0.676    |
| break_white | 2136   | 1582      | 0.75      | 0.888  | 0.837 | 0.509    |
| zebra       | 2136   | 781       | 0.718     | 0.151  | 0.215 | 0.066    |

| Metrics  | Train Loss | 
|:--------:|:----------:|
| ![metrics](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/03403071-4b7e-4363-ab95-d52da9aaec61) | ![train](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/e2bd30dd-c3bc-4bdc-90e0-a21f0fd5dd9f) |

| Valid Loss  | Learning Rate | 
|:-----------:|:-------------:|
| ![val](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/227f8d27-ffaa-47cd-b5c5-fb79f8637b74) | ![lr](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/70ec87ad-4a8a-4704-8beb-18f8e359e376) |

| F1 Curve   | Precision Curve | 
|:----------:|:---------------:|
| ![F1_curve](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/f2810930-5226-42b8-824e-df51c3f036f7) | ![P_curve](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/4fb33ac1-1787-4dee-bdd2-00de35e984e5) |


| PR Curve   | Recall Curve | 
|:----------:|:------------:|
| ![PR_curve](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/6df7bd1c-61ae-4ea8-9339-6ac063fd0d1f) | ![R_curve](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/4e0c5d1d-9238-4716-8441-97b3eda933d3) |

### Metrics:: 2023-07-05

* Dataset Name: 2023-07-05

* Model Name: train-2023-07-05

| Class       | Images | Instances | Precision | Recall | mAP50 | mAP50-95 | 
|:-----------:|:------:|:---------:|:---------:|:------:|:-----:|:--------:|
| all         | 1952   | 7062      | 0.862     | 0.861  | 0.884 | 0.602    |
| solid_white | 1952   | 5480      | 0.952     | 0.869  | 0.93  | 0.698    |
| break_white | 1952   | 1582      | 0.773     | 0.854  | 0.839 | 0.507    |

| Metrics  | Train Loss | 
|:--------:|:----------:|
| ![metrics](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/527bcfa7-7f85-4581-be97-b9bfc6beb79c) | ![train](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/8e488bca-bdcd-4e88-a162-6a50e10f0127) |

| Valid Loss  | Learning Rate | 
|:-----------:|:-------------:|
| ![val](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/95e75172-030c-4e6c-8d84-a60542060c15) | ![lr](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/f8c743e2-8e6b-4e38-9992-ea1b676f5acb) |

| F1 Curve   | Precision Curve | 
|:----------:|:---------------:|
| ![F1_curve](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/7b802669-99ac-4dcf-b937-dbfa61156c8c) | ![P_curve](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/942dddb1-7d31-48e7-b678-99ff1506ee39) |

| PR Curve   | Recall Curve | 
|:----------:|:------------:|
| ![PR_curve](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/01374758-d4dd-4d26-8562-d8ca266ea6e4) | ![R_curve](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/26d207ca-eea9-4684-b17e-73d3786471aa) |

### Metrics:: 2023-07-10

* Dataset Name: 2023-07-10

* Model Name: train-2023-07-10

| Class       | Images | Instances | Precision | Recall | mAP50 | mAP50-95 | 
|:-----------:|:------:|:---------:|:---------:|:------:|:-----:|:--------:|
| all         | 1952   | 7062      | 0.855     | 0.855  | 0.879 | 0.606    |
| solid_white | 1952   | 5480      | 0.959     | 0.843  | 0.93  | 0.7      |
| break_white | 1952   | 1582      | 0.751     | 0.867  | 0.828 | 0.512    |

| Metrics  | Train Loss | 
|:--------:|:----------:|
| ![metrics](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/23ab7ee7-8c11-4b90-b25b-b01e5ca04d44) | ![train](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/be3dea38-a734-4fff-a9d7-9ded23d22028) |

| Valid Loss  | Learning Rate | 
|:-----------:|:-------------:|
| ![val](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/d08b5816-e03e-4c55-b46e-78c24e7c4ed6) | ![lr](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/2fd043d9-fd78-455d-9633-2e5a6b671dfe) |

| F1 Curve   | Precision Curve | 
|:----------:|:---------------:|
| ![F1_curve](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/80951d3a-6a71-455d-9358-31f94767f1dd) | ![P_curve](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/4f266f93-145c-4b1e-af69-9feb68aaedfe) | 

| PR Curve   | Recall Curve | 
|:----------:|:------------:|
| ![PR_curve](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/12cd117b-0736-4c7a-bdcd-441387ab809f) | ![R_curve](https://github.com/Muzalevsky/laneDetectionMedium/assets/26322075/86150c17-bac9-44e0-85e9-7b103386d0c0) |