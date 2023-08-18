The program has an included configuration file to allow for different options.

The default configuration file looks like this:
```
[------------- Program Options -------------]
all of these options only accept = 'true' or 'false' 
If you think you messed up the configuration file, just delete it and re-run the program 
it will generate a new one with default values. 
	 
You can view my source code at 
https://github.com/EthanPilz/UW-Odegaard-Paging-Automator

[Cell Borders]
borders = true

[Request Notes Resizing]
resize_requestnotes = true

[Automatically print]
print = true

[Start at downloads folder for spreadsheet file select]
downloads_start = true

[Output new file to downloads folder]
output_to_downloads = true
```

## Cell Borders (default: true)
Setting this to true places borders on all 4 sides of every cell to increase readability of the sheet.
![image](https://github.com/EthanPilz/UW-Odegaard-Paging-Automator/assets/5855600/2f66c089-4e86-4118-995b-3436b7d23bc7)

## Request Notes Resizing (default: true)
Setting this to true will automatically lower the size of the "Request Notes" column to be 20 units, if the column would have been over 50 units. Setting this to false is potentially dangerous, as most request notes are useless anyway and incredibly long. They destroy the scaling of the document and will make the text virtually unreadable when printed out.

## Automatically print (default: true)
Setting this to true will make the page open in excel and print automatically as soon as the formatting is done. The printer chosen is the one that is set as the default printer by the system.

## Start at downloads folder for spreadsheet file select (default: true)
Setting this to true makes the file browser prompt automatically start at the local Downloads folder. Just a way to save time.
If set to false, it will open the directory that the program is stored in.

## Output new file to downloads folder (default: true)
Setting this to true places the formatted output file in the downloads folder automatically.
If set to false, the user will be prompted with another dialog box to specify a location to output the new file.