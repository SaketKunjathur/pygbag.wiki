# In this chapter, you will test out pygbag
So, now we will check out how to run our games on web using pygbag.

## Creating a project
Firstly, make a folder. This folder would include all your game files.

Now, add a main.py inside that folder and put this code inside it<br>
```
import asyncio
import pygame

pygame.init()
pygame.display.set_mode((320, 240))
pygame.display.set_caption("TEST")


async def main():
    count = 3

    while True:
        print(f"""

        Hello[{count}] from Pygame

""")
        pygame.display.update()
        await asyncio.sleep(0)  # very important, and keep it 0

        if not count:
            pygame.quit()
            return
        count = count - 1

asyncio.run( main() )
```
You don't need to understand what this code does, for now, as this is just some test code to check if you have the right setup.

## Running your code with pygbag
Now open your command line and and get into the parent directory of the folder you had created.
> Parent directory as in the directory which holds the folder.
Now type this command into it and press enter<br>
`pygbag folder_name`<br>
replace folder_name with the name that you gave to your game folder.

After running this command go to your preferred web browser, and go to https://localhost:8000 and it should show something like
![image](https://user-images.githubusercontent.com/78538391/169882643-a93622e2-99fe-4f71-90ed-017ab2da51c6.png)
> Don't worry if you didn't get the same result, just try redoing the previous steps, and if even that doesn't work, you can feel free to join the [pygame discord server](https://discord.gg/653AkjMd) and ask your queries there!

If you were able to complete this step, congratulations you were successfully able to setup pygbag and also able to test it out.

Let's go to the next tutorial:
* Next: Project Setup
* Previous: Installation