# Fundamental Server Architecture

<img width="551" alt="image" src="![image](https://user-images.githubusercontent.com/19147730/236159064-8ae5b652-efa6-407e-839a-abedbecfe953.png)">

The goal is to dockerize each of the 3 core parts of Poseify (TS Frontend, C# Backend and Python Script).
Using docker files allows us to deploy quickly on various environments and is a good starting point for scalability.

The docker files will be documented in detail once we have them.

# Enviroments
- local
  - Used for local testing, every developer should work locally on code changes
- testing
  - Resource provided by HSLU. Can be accessed via wipro-fs23-mpullen.el.eee.intern
- _prod_
  - Not yet further defined