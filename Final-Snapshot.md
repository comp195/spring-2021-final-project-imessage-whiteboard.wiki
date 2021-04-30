# Completed activities:
Most recently, I finished the networking, which was a complete bear of a task. In its current state, my app does what I proposed it would do at the start of this semester: One user's text and drawings are instantaneously transferred to another user's whiteboard in a completely collaborative style. Another thing I pushed recently was a settings page. It's just something simple to let a user change their font size and the color of their scribbling. All in all, the app is done! In the next section, I'll explain some features I cut in order to make the app better and let me finish on time. 

# Postponed features and adjustments:
I would love to refactor a lot of this code in the future as there is a lack of organization in the main Swift class. That would require the use of some Swift delegators, which are somewhat complex to implement. I'll leave that in the "Future goals" category.

I also ditched the idea of letting people download their whiteboards. It would be nice but isn't part of the core functionality of my project. At some point, I had to do a slightly smaller number of tasks and do them well instead of doing all of them in a subpar manner. One good goal for me in the future is to try and work in a team instead of working alone! While it was more practical for me to work alone this year, future apps could benefit from others' time as well so all tasks can get accomplished in the allotted time. 

# Project plan:
The project plan has been updated and a PDF can be found in the repo. 

# Testing:
For this project, I chose to go with a more well-rounded system test instead of individual unit tests. I don't feel that Swift is built for unit tests so much as other languages. Given that XCode comes with a beautifully integrated emulator, I began by testing on one emulated device for features such as drawing, adding and moving text boxes, and altering user settings. To test the networking, I wrote a brief script that sends data to the server in the same way a client device would and watched the server output for any malfunctions. Eventually, I worked my way up to a full system test with two iOS devices. The devices were my iPhone and a friend's iPad. The test worked very well, but both devices are tragically old and I would love to someday do a test with updated devices to ensure my program works across different versions of Apple's hardware and operating system software.

# Challenges 
- The biggest challenge was serializing data and working with iMessage sessions to transfer data from client to server. Eventually, after hours of looking through the Swift docs, I was able to outline the architecture for it and complete it. 
- challenge number 2 was learning Swift. I find it to be a really powerful and elegant language, with a few sharp corners. I struggled with delegates and learning to use the emulator, but once I figured them out, those tools really helped me out.