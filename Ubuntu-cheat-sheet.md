Command mode

:

Particular line number
:34

:q! quite don't save anything



Line:

$ will take you to the end of a line of code
0 will take you to the start of a line of code
dd will delet a line

File::

gg will take you to the top of the list
:$ will take you to the end of the list

Working on multiple files at once:

:split 
	* to move between windows ctl-w-w ctl-w

:hide
gets rid of window (you'll be prompted to save changes before you exit)

Search

/whatyou'researuchingfor
(press n to go to the next match)

Modes:
i for insert mode (so I can type things)

expace to get back to command mode

writing and exiting
:wq! write and quite no matter what. (! forces the command)
:w writes the file without quitting. 
:wq writes and quits but if there is an error it will stop
: