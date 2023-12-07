# What is Poseify Mobile

Poseify Mobile is a motion capture mobile application designed to enable users to create FBX and BVH animations based on videos recorded on their smartphones. This app is particularly aimed at early adopters in its current stage, offering them an opportunity to access and use the app during its early development phase.

Key features and aspects of Poseify Mobile include:

1. **Motion Capture Technology**: Utilizing advanced motion capture techniques, the app allows users to transform video recordings into animation files, which can be highly useful for animators, game developers, and digital artists.

1. **Output Formats**: The app supports popular animation file formats like FBX (Filmbox) and BVH (Biovision Hierarchy), making it compatible with various 3D animation and game development software.

1. **Mobile Compatibility**: As a mobile application, Poseify provides the convenience of capturing motion data using just a smartphone, without the need for specialized motion capture equipment.

1. **Early Access Program**: Currently available for early adopters, Poseify Mobile offers access to its APK (Android application package) for users who sign up for early access. This program allows users to test the app and provide feedback, helping the developers refine and improve it before a wider public release.

1. **Feedback and Development Participation**: The app developers encourage feedback from early users to identify bugs, gather suggestions for new features, and understand user preferences. This collaborative approach aims to enhance the app’s functionality and user experience.

1. **Target Audience**: The app is likely targeted at professionals and enthusiasts in fields like animation, game development, visual effects, and digital content creation, who require a practical and efficient tool for motion capture.

# Login

The login screen is the first interface users encounter when opening the app.

![image](https://github.com/fierc3/poseify/assets/16936182/6fe3389d-4db6-435a-bea7-5313fcc58dfe)

## Dual Functionality
- **Authentication**: The primary purpose is for user authentication.
- **Information Board**: Additionally, it serves as an information board.

## Server Status and Developer Messages
- **Server Availability**: Since the servers are not operational 24/7, the current state of the server is prominently displayed here.
- **Developer Communications**: Along with the server status, there's a section for messages from the developers, providing updates, information, or alerts.

## Login Method
- **Poseify Identity Server**: Login is facilitated through the Poseify identity server, which currently supports Google logins.
- **Feedback for Additional Logins**: If users wish for more login methods, they are encouraged to suggest them via the feedback form available at the bottom of the wiki.


# Animations List

The Animations List serves as the home area of the app, providing users with an overview of all their animations.

![image](https://github.com/fierc3/poseify/assets/16936182/7b7473ee-28b8-48fd-b977-e05617140881)

## Animation States
The icons on the left indicate the state of the animations:
- **Error**: Indicates an issue during the creation process.
- **Queued**: The animation process is pending due to the GPU being busy.
- **Processing**: The animation is currently being processed by the GPU.
- **Success**: The animation is ready for viewing.

## Interaction
- **Successful Animations**: Tapping on a successful animation opens a 3D preview, where users can share the animations as FBX or BVH files.
  
![image](https://github.com/fierc3/poseify/assets/16936182/2e76b692-e787-480e-b477-e0f3c5db73e3)
  
- **Unsuccessful Animations**: Selecting a failed animation displays a prompt with details about its current state.

# Recording

To create animations, users need to record the desired motion using their mobile phone camera. Uploading existing videos will be a future feature.

### Camera Access
- The app requests camera access before recording. Users must grant permission to proceed.

### Motion Capture Options
Currently available for early access:
- **Single Full Body**: Creates an animation from a single video. For optimal results, include only one person in the frame, who must remain visible throughout.

In development (not yet accessible):
- **Face Capture**: Captures facial animations.
- **Hands Capture**: Focuses on hand movements.
- **Full Capture**: Combines all the above methods for a comprehensive animation.

### Recording Procedure
- Users can record using either the front or back camera.
- Start recording by pressing the button at the screen's bottom.

**Note**: During the early access phase, recording options might be limited to prevent GPU overuse. This will be addressed in the full release.

# Settings

This section includes various non-core functionalities, such as:
- Contacting developers.
- Signing out.

# Demos

### How to use Poseify Mobile with Unity

https://youtu.be/qDL95QBMFcg

[![Unity Tutorial](https://img.youtube.com/vi/qDL95QBMFcg/0.jpg)](https://youtu.be/qDL95QBMFcg "Unity Tutorial")

### How to use Poseify Mobile with Blender

[poseify2mixamo.json](https://github.com/fierc3/poseify/files/13598069/poseify2mixamo.json)

https://youtu.be/JAYB9XkWBoY

[![BlenderTutorial](https://img.youtube.com/vi/JAYB9XkWBoY/0.jpg)](https://youtu.be/JAYB9XkWBoY "BlenderTutorial")


# Early Testing and Feedback

- **Early Testers**: Interested in joining as an early tester for free? Please sign up via the [form](https://forms.gle/HB9j2V7wnwynn53B6). Thank you! ❤️
  
- **Feedback**: If you are an early adopter or have seen the Poseify App demo, your feedback is invaluable. Please share it through our feedback [form](https://forms.gle/sDNKcVtTeGVmk19DA). Thank you, again! ❤️
