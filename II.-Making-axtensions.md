# Making an axtension

Making an axtension would require you to understand the command system for this example.

## Making a command

To make a command, we'll first create a new .vb file **_(if axtension, else, add it commands.vb)_**.

If that's made, let's continue.

Then, you need to write this small code:

`Sub CommandCommandName(args As Array)`. Where "CommandName" is the name of your command.

Then, we'll write some code inside:

```vbnet
if args.Length = 1 then
Console.WriteLine("Hello, World!")
else
ThrowErrorLog("YourCommandName", "Argument usage is not allowed")
end if
end sub
```
