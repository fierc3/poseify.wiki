# Datastructure
Uploads will be saved to the file system, so the VideoPose3D python script has easy access to them. 

/Uploads/[USER-GUID]/[UPLOAD-GUID]

After processing an upload, the result will be saved to the same location.

The relevant resulting files will be:

* [UPLOAD-GUID].mp4.npz -> the joint positions file
* [UPLOAD-GUID]_result.mp4 -> the preview of the joint positions side by side with the original upload

After processing an upload the original file will be deleted. 

An intermediate file resulting from detectron ending in .npy will be deleted aswell.

# Database
![image](https://user-images.githubusercontent.com/19147730/236154564-61b5a8b3-2264-4a57-833a-3da1fc492f5d.png)

For the database RavenDB will be used which is a very young and cutting edge NoSQL database.

Estimation documents will be where a finished estimation and its preview will be attached to. 

An enum "Estimationstate" is used to track the state of an estimation, that will also be reflected to the end user on the frontend