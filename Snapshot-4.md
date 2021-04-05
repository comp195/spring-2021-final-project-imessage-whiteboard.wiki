# Completed activities:
- Gantt chart has been updated again! I moved some items' dates to accommodate for previous items that took longer than expected (networking in general is taking way longer than I thought) and marked the download feature as a stretch goal.
- Client-side updates: the swift code now connects with a server and updates that server accordingly when they draw. A second user is also updated when the first user makes edits to the board.
- Server-side updates: minor bug fixes
- Real-time testing is underway now. I was able to connect my iPhone 7 and an iPad to try things live.

# Activities to be completed:
- The main goal right now is figuring out the app's networking. While the clients and server communicate well, I need them to be able to update more than just text, but also drawn input. I'm in the process of serializing the board (taking it from pixels to bytes) so I can send it across the network. That's really not a trivial task so it's taking a while.
- Some debugging still needs to be accomplished with the text boxes. I'm not satisfied with their default dimensions and the keyboard options.


# Gantt chart
- The Gantt chart can be accessed at https://app.agantty.com/?locale=en#/project/771937. A PDF is also included in the canvas assignment and the github code.

# Challenges 
- The biggest challenge is serializing data and working with iMessage sessions to transfer data from client to server.