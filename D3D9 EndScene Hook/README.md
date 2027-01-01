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

## Function Hooking with Detours in C++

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

## Detours Internals: An Assembly-Level Breakdown

To see what happens behind the scenes, let's run the example we've written under a debugger.

> [!NOTE]
> Before proceeding, make sure to build the project in Release mode. We won't go into the details here.

I used [WinDbg](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/) as the debugger and [Cheat Engine](https://www.cheatengine.org/) for this example because it makes it easier to visualize what we're looking for.\


I placed breakpoints before and after the Detours operations to compare the Add function before and after it is modified:
<br>
<br>
<img width="868" height="287" alt="image" src="https://github.com/user-attachments/assets/a2a72079-e5da-4e1a-a831-8433100b502b" />
<br>
<br>
At the first breakpoint, we can see that the original code of the Add function is still untouched:
<br>
<br>
<img width="498" height="167" alt="image" src="https://github.com/user-attachments/assets/d2707d4a-f550-4cc5-a4e9-748342623e60" />
<br>
<br>
Detours needs to place a JMP instruction at the beginning of `Add` to redirect execution to `HookedAdd`.\
However, inserting an instruction would shift the existing code and potentially break address references.\
Instead, Detours overwrites the first few instructions while preserving them for later execution.

On the 32-bit x86 architecture, a near relative JMP instruction occupies 5 bytes.\
If the first instruction were also 5 bytes long, things would be simpler, as we could simply replace it with the jump.\
In our case, overwriting only the first 5 bytes would partially overwrite the third instruction, leaving it corrupted.

> [!NOTE]
> It's important to remember that the overwritten instructions are not discarded; they are preserved to be executed later.\
> These bytes are commonly referred to as **stolen bytes**.


What we know for sure is that we need the first 5 bytes to replace them with the JMP instruction.\
Since taking these bytes would corrupt the third instruction, our stolen bytes will total 6 bytes in this case (the first three instructions).

Replacing the first 5 bytes leaves the remaining byte (`08`).\
Detours replaces it with a padding instruction such as `INT 3` (CC) or `NOP` (90).
<br>
<br>
<img width="523" height="146" alt="image" src="https://github.com/user-attachments/assets/cce2a631-21a1-4cf3-8fa1-37ad8eacc732" />
<br>
<br>
The changes are highlighted in green, while the orange address marks where execution resumes once the stolen bytes are executed.

Now, let's take a look at `HookedAdd`:
<br>
<br>
<img width="767" height="224" alt="image" src="https://github.com/user-attachments/assets/12bb8105-3a53-4c7b-b8ee-4da9f51120ec" />
<br>
<br>
This is our HookedAdd function, which prints "Function Intercepted".\
The interesting part here is the final `JMP` instruction, which redirects execution to the address stored in `OriginalAdd`.
<br>
<br>
Initially, `OriginalAdd` pointed to `Add`.\
After the hook is installed, it points to a separate memory region (probably allocated at runtime using [VirtualAlloc](https://learn.microsoft.com/en-us/windows/win32/api/memoryapi/nf-memoryapi-virtualalloc)),\
This region, known as the **Gateway** which contains the stolen bytes and a jump back to the remaining instructions of `Add`.\
<br>
The address highlighted in blue (0x00D000D8) is the entry point of the Gateway. Let's take a look at what it contains.
<br>
<br>
<img width="582" height="98" alt="image" src="https://github.com/user-attachments/assets/12600591-4b85-4ea7-be4c-d1f44ebcf3c9" />
<br>
<br>
Here we see the overwritten instructions, followed by a JMP back to the address previously highlighted in orange.\
This way, we preserve the original execution flow of the function.
<br>
<br>
This technique is also called Trampoline Hooking because execution "bounces" to the hook and back to the original function.
