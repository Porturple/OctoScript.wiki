# Documentation for the OctoScript project!

Color Commands:
To change the color of the background or foreground, simply use the Color command. This command allows you to change colors simply by typing your favorite color!
    Backcolor
    Forecolor
Enter your color after you type either of those statements.
`Example: Backcolor 
    Green`
`Example: Forecolor Black`
List of colors:

    Blue
    Red
    Green
    Purple
    Yellow
    Pink
    Cyan
    Black
    Gray
    Dark Gray


Text Commands:
To generate text on the screen, use the Echo command and the text you want to use!
Examples: 
    `Echo Porter is a great programmer!`
    `Echo Press any button to continue...`


Wait:
Waits until key is pressed.
`Example: Wait`


Clear:
Clears console.
`Example: Clear`


Random:
Picks a random number. This command is unique as it uses multiple lines. This is shown in the example.
Example: 
`Random:`
`1`
`5`
Picks a random number between 1 and 5.


Delay:
Pauses program for a specified amount of time.
Example: 
`Delay 2000`
Pauses program for 2 seconds (or 2000 milliseconds)


Ifinput/Endif:
If specified text is entered, do something.
    Ifinput - If user input is a certain string of text.
    Endif - Signifies that the If statement has ended.
Example: 
`Ifinput Hello`
`Echo Greetings!`
`Endif`
Note: Make sure to add Endif at the end of every If statement.


Echo.:
Creates blank line.
`Example: `
`Echo.`


Setint:
Sets a custom integer.
Example: 
`Setint: 90     //sets integer value to 90.`
`MyInt:     //calls the integer MyInt`


Getint:
Writes an integer.
Example: 
`Getint MyInt`


Intrandom:
Generates integer with random amount.
Example: 
`Intrandom:`
`1     //minimum `
`5     //maximum`
`test     //name`


Ifint:
Generates integer with random amount.
Example: 
`Ifint: MyInt     //Gets integer`
`90      //If integer is equal to amount (ex. 90)`


Ifint: 
If integer is specific amount...
Example: 
`Ifint: MyInt     //Gets integer`
`90      //If integer is equal to amount (ex. 90)`
`Echo If amount is 90 do the code below it`
`Wait`
`Endif     //All if statements must end with an Endif.`


Playsound:
Plays a .wav file.
Example:
`Playsound C:\rickroll.wav     //Plays a sound at specified file path.`


Softreset:
Seamlessly restarts program. Keeps integers and values.
Example:
`Softreset`


Hardreset:
Resets the console, integers, and values.
Example:
`Hardreset`