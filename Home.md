# RDF 
SPO , Representation S - URI  , P - URI , O - Literal or URI


![image](https://user-images.githubusercontent.com/118174862/204338045-61c63e7d-57d2-4df3-82ec-a9c276c376e0.png)

Data Type supported are XML datatype
![image](https://user-images.githubusercontent.com/118174862/204338458-526b79e7-e283-41ee-9953-46bd313f651a.png)


Convert LPG to RDF
![image](https://user-images.githubusercontent.com/118174862/204342174-04b60483-b7cf-4649-96b1-c284fce3b6ee.png)
 
Difference between LPG and RDF
<img width="861" alt="image" src="https://user-images.githubusercontent.com/118174862/204496619-4f94d58b-ed07-47e4-9f1a-4c22aab2a8f8.png">

<img width="838" alt="image" src="https://user-images.githubusercontent.com/118174862/204557886-768e7024-050f-45d3-907b-db338271413f.png">

<img width="851" alt="image" src="https://user-images.githubusercontent.com/118174862/204558444-adf7f7ad-81d4-4f28-8cda-fd2f574d6470.png">

<img width="802" alt="image" src="https://user-images.githubusercontent.com/118174862/204563679-312c2e26-d799-46c4-aa0b-dfeb454ef9f7.png">


## Modelling
<img width="855" alt="image" src="https://user-images.githubusercontent.com/118174862/204560355-e4753bce-ac7c-42ae-a120-0569585b0d52.png">

## Storage
LPG -- Traverse in query i.e chasing points on disk as they are connected while in RDF it looks index 
<img width="856" alt="image" src="https://user-images.githubusercontent.com/118174862/204579271-cba1e6a4-437d-426e-95c9-30d70d599c99.png">

## Inference is Not Possible
<img width="851" alt="image" src="https://user-images.githubusercontent.com/118174862/204582414-1fe04831-cafb-43d2-833d-a00180a05333.png">

select ?who where ?who livesin England -- Can't be inferenced we have to write full query Select ?x where ?x livesin ?city and ?city cityIn England  
<img width="874" alt="image" src="https://user-images.githubusercontent.com/118174862/204588224-50e5e379-bda4-4d4e-bfe2-eb93cf044e2f.png">


## Mapping
in RDD each statement is a Edge 
![image](https://user-images.githubusercontent.com/118174862/204862280-3866ab70-f448-4376-8649-9d9e6d9b88f7.png)
