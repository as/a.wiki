# Look
Look inspects the text around the cursor. It is triggered with mouse button 2. In standard Acme, issuing a look in the column tag or main tag is a no-op. In A, this fires a look event in all of the column's windows. If a look triggers in a grid tag, all columns issue the look event to their respective windows.

![](https://github.com/as/a/raw/master/jump.png)


# Install

Install interpolates an Edit command on every call to a window's SetOrigin or Refresh method. Combined with the 'h' subcommand this compiles an on-the fly syntax highlighter for the given expression.

***

`Install ,x,github,h`

![](images/install1.png)

***

# Notes

- Install is not a standard Acme command (neither is `h`)
- Install can not be chained
- Colors can not be chosen
