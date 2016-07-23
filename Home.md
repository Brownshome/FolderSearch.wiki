#Folder search usage guide
##Basic Usage
![Usage Image](https://raw.githubusercontent.com/Brownshome/FolderSearch/master/UsageGuide.PNG)

1. Select the folder or folders to search in, the tool will traverse all subdirectories in each folder.
2. Select the file that contains the terms to search for.
3. Select the search rule file to use, this file dictates what data is collected while searching. The tool searches the `./rules` directory for files matching `*.search` and attempts to parse the file. Any invalid files in this directory will cause subsequent files not to be read and an error message to be generated.

##Making Rule Files
The rule files are a flat text format made of rules separated by a line as shown in the example below.
    
    EXCLUDE_FILE
    .
    
    INCLUDE_FILE
    .*.txt
    
    GROUP_TAG
    ^--(?<>)
    
    EXCLUDE_LINE
    .
    
    INCLUDE_LINE
    =
    
    EXCLUDE_LINE
    ^--
    
    SEARCH_MATCH
    (?<paramater>/w+) = %search%(\W|$)