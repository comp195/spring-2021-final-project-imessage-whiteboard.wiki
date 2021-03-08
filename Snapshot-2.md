# Completed activities:
- Gantt chart has been updated with more detail and new milestone for the end of the semester/symposium day
- Wrote the python server to store the history of the whiteboards and communicate over sockets 

# Activities to be completed:
- Set up Swift TouchUI library to record what a user touches on the screen
- This task was scheduled for last week but is behind
- The next task is to take user input via text boxes, not just touch

# Gantt chart
- The Gantt chart can be accessed at https://app.agantty.com/?locale=en#/project/771937. Professor Canniff and Kyle should be added to the Gantt chart's page so that they can see it. If this does not work, please email me.
- The Gantt chart has also been updated so that every task has a few bullet points of details instead of just a title. Click a task in Agantty to expand the details.

# Challenges 
- Creating sockets clientside has been difficult. I am thinking now that a peer-to-peer connection will not work because the iMessage Swift framework does not allow developers to access the IP addresses of the devices in the iMessage session. This means that I can not set up a socket between the two devices because I do not know their IP addresses. So, I will make this a client-server architecture instead since I can set the python server to operate at one static IP address (probably using AWS for this) and instruct each device on the client-side Swift code to connect to that IP.