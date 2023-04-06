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
![grafik](https://user-images.githubusercontent.com/19147730/230272795-ead5b924-04c7-44a7-8e31-f4a54b17d9ae.png)

For the database RavenDB will be used which is a very young and cutting edge NoSQL database.

Estimation documents will be where a finished estimation and its preview will be attached to. 