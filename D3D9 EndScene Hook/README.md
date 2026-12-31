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

Before getting into EndScene, it helps to mention the main game loop.\
Most games run a continuous loop that reads input, updates world state and camera positions, and renders the current frame.\
FPS (frames per second) comes straight out of that cycle: you either count how many frames finish in one second
<br>

Inside that loop, what is EndScene?\
In Direct3D9, it is a method on IDirect3DDevice9 that marks the end of drawing the current scene for that frame.\
By the time it runs, the game has already updated the camera, world, and characters, right before the frame moves on to presentation.\
That timing makes it a practical place to hook and draw our UI in sync with the rest of the frame.\

So what we really want is to redirect calls to EndScene into our own code, and then still let the original EndScene run.\
This technique is called a detour. Before we dive deeper into the details, let's look at a quick C++ example.

Start with a small function:
```cpp
__declspec(noinline) int Add(int a, int b)
{
    return a + b;
}
```

The `__declspec(noinline)` keyword is a directive to the Microsoft compiler that prevents it from performing an optimization called\
`Function Inlining` (Replacing a function call with the body of the function itself) so it stays a real callable address we can hook.

Create a function pointer for the original function:

```cpp
int (*OriginalAdd)(int, int) = Add;
```

Write the detour function that intercepts the call, prints a message, and forwards execution to `OriginalAdd`:

```cpp
int HookedAdd(int a, int b)
{
    std::cout << "Function intercepted!" << std::endl;

    return OriginalAdd(a, b);
}
```

Now wire them up inside a Detours transaction:
```cpp
DetourTransactionBegin();
DetourUpdateThread(GetCurrentThread());
DetourAttach(&(PVOID&)OriginalAdd, HookedAdd);
DetourTransactionCommit();
```

These functions come from the [Microsoft Detours](https://github.com/microsoft/detours) library, while GetCurrentThread is a standard Windows API call.\
Once that succeeds, a normal call:

```cpp
int result = Add(5, 10);
```

goes through `HookedAdd`, producing:
```
Function intercepted!
```
