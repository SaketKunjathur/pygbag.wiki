# In this chapter you will learn how to setup your project

## Use assets
So to include and use an asset, you would need to ad all the assets inside an assets folder. That would fix you program.

## Importing other libraries
This works the same as how normal import work, here you won't be needing to change anything as such.

>NOTE: There's an issue related to the numpy module, and using it would break your game, so I suggest not to use it.

## Code
You won't need to change much of your code to enable it to run with pygbag.
The necessary changes you need to make are: 
1. Add an `import asyncio
2. encapsulate your variable declarations(other than the window as other functions might use it too) and mainloop inside the main() function. don't forget to make it an async function (just put async before def)
3. write this line right after `pygame.display.update()`, `await asyncio.sleep(0)`
4. In the last line of the program, out side th main function write this line `asyncio.run( main() )`
> NOTE: Don't write anything after this line as this line is kind of like running the code and anything after this line would be ignored by the program.

Let's go to the next chapter:
* Next: Bonus! Uploading your game on itch.io
* Previous: Templates