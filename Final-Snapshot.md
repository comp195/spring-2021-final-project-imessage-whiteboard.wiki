# Completed activities:

# Postponed features and adjustments:

# Project plan:

# Testing:
For this project, I chose to go with a more well-rounded system test instead of individual unit tests. I don't feel that Swift is built for unit tests so much as other languages. Given that XCode comes with a beautifully integrated emulator, I began by testing on one emulated device for features such as drawing, adding and moving text boxes, and altering user settings. To test the networking, I wrote a brief script that sends data to the server in the same way a client device would and watched the server output for any malfunctions. Eventually, I worked my way up to a full system test with two iOS devices. The devices were my iPhone and a friend's iPad. The test worked very well, but both devices are tragically old and I would love to someday do a test with updated devices to ensure my program works across different versions of Apple's hardware and operating system software.

# Challenges 
- The biggest challenge was serializing data and working with iMessage sessions to transfer data from client to server. Eventually, after hours of looking through the Swift docs, I was able to outline the architecture for it and complete it. 