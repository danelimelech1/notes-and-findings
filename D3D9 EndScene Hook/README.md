## Overview

In my last crackme write-up, I briefly covered a few DirectX functions.\
That reminded me of when I used to play SA-MP, a multiplayer mod for GTA: San Andreas.\
I always wondered how the developers added their own UI to the game, including the chat and the player list.
<br>

When you want to draw a UI, your first thought might be to put a transparent window over the game and draw on it.\
This works well enough for chat because it stays in the same spot on the screen.
<br>
<br>
<img width="807" height="167" alt="image" src="https://github.com/user-attachments/assets/d8db58ef-38e1-405e-9e25-ec66847509dd" />
<br>
<br>
But when text or a marker is attached to a point in the 3D world, you need to recalculate its screen position as the camera moves.\
If the overlay uses camera data from a previous frame, the text can look like it’s lagging behind the point it’s attached to.\
The extra rendering work can also affect FPS.
<br>
<br>
<img width="807" height="364" alt="mta-markers-matched" src="https://github.com/user-attachments/assets/1aadf87f-5003-411a-ba3e-fd7b35ca582c" />
<br>
<br>

## Drawing with an EndScene Hook

Another option is to draw the UI as part of the game’s existing render cycle.\
Here, we’ll look at how an EndScene hook lets us draw our UI in the same frame.
