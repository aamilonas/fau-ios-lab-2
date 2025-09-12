# Project 2 – Instaparse (Part 1)

**Submitted by:
** Angelo Milonas  
** Z23473813

Instaparse is an iOS app that recreates some of the core functionality of Instagram while introducing concepts from BeReal. Users can sign up, log in, and persist sessions with a remote Parse backend hosted on Back4App. They can create posts by selecting an image from their photo library, adding a caption, and uploading it to the server. Posts are displayed in a feed, complete with username, image, caption, and timestamp.  

------------------------------------------------------------
Required Features
------------------------------------------------------------
The following required functionality is completed:  
- [x] User can **sign up** for a new account using Parse backend  
- [x] User can **log in** to an existing account  
- [x] User can **log out** of their account  
- [x] Login credentials are **persisted** across app launches  
- [x] User can **pick an image** from the photo library using `PHPickerViewController`  
- [x] User can **create a post** with a caption and image, saved to Parse server  
- [x] User can **view posts** they created in a scrolling feed  

------------------------------------------------------------
Additional Features
------------------------------------------------------------
- [x] Error handling with alerts for sign-up, login, and post failures  
- [x] Basic session management using `NotificationCenter` for login/logout state changes  
- [x] Lightweight image compression before upload to meet Parse’s file size limits  
- [x] Asynchronous image fetching in feed cells using AlamofireImage, with request cancellation on reuse  

------------------------------------------------------------
Video Walkthrough
------------------------------------------------------------
<img src="lab2-amilonas2018.GIF" width="400" alt="Project 1 Demo">

------------------------------------------------------------
Notes
------------------------------------------------------------
What I learned / challenges:  
- Configuring and deploying a **Parse backend** on Back4App  
- Initializing and working with **ParseSwift SDK** in Xcode  
- Handling **user authentication** flows with `ParseUser` (sign up, login, logout, persisted login)  
- Using **PHPickerViewController** to select and process images from the photo library  
- Converting `UIImage` to compressed `Data` and uploading with `ParseFile`  
- Updating the **feed with remote posts** and asynchronously loading images without blocking the UI  

------------------------------------------------------------
Tech Stack
------------------------------------------------------------
- UIKit, Auto Layout  
- ParseSwift SDK with Back4App backend  
- PhotosUI (`PHPickerViewController`)  
- AlamofireImage for async image loading  
- Swift 5, Xcode (iOS 17 simulator)  

------------------------------------------------------------
How to Run
------------------------------------------------------------
1. Clone the starter project (`lab_2.zip`) or open the finished project in Xcode.  
2. Add your Back4App keys (Application ID, Client Key, Server URL) into `AppDelegate`.  
3. Select an iPhone simulator (or physical device).  
4. Run the app.  
5. Create a user account, log in, pick an image from the photo library, and share your first post.  

------------------------------------------------------------
License
------------------------------------------------------------
Copyright 2025 Angelo Milonas  

Licensed under the Apache License, Version 2.0 (the "License");  
you may not use this file except in compliance with the License.  
You may obtain a copy of the License at  

    http://www.apache.org/licenses/LICENSE-2.0  

Unless required by applicable law or agreed to in writing, software  
distributed under the License is distributed on an "AS IS" BASIS,  
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.  
See the License for the specific language governing permissions and  
limitations under the License.  
