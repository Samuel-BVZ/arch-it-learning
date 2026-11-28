# Lesson 1: Filesystem Navigation 

## Topics 
 -Linux filesystem hierarchy
 -Root directory
 -Home directory
 -Terminal navigation 

## Important Directories

'/' - Root filesystem
'/home' - User directories 
'/etc' - Configuration files 
'/var' - System data and logs
'/usr' - Applications and resources
'/tmp' - Temporary files 
'/dev' - Device Interfaces
'~' - Shorthand for home directory

## Commands Learned 

'pwd' - Shows current directory
'ls' - Lists files and folders 
'ls -la' - Lists hidden and visible files 
'cd' - Changes directory
'clear' - Clears terminal ouput

## Exercises 

    Exercise 1:
        Command: 'pwd' 
        Purpose: Identify current directory 
        Output: /home/samuel
        
    Exercise 2:
        Command: 'ls'
        Purpose: Look at the folders inside home directory
        Output: Showed all personal folders and files inside the home directory 

    Exercise 3: 
        Command: 'cd ~/Projects/arch-it-learning'
        Purpose: Moves into a specific repository
        Output: Switched from my home dircetory to my 'arch-it-learning' repository 

    Exercise 4: 
        Command: 'pwd' 
        Purpose: Verifies location change 
        Output: /home/samuel/Projects/arch-it-learning

    Exercise 5:
        Command: 'ls -la'
        Purpose: Looks at the files and folders inside repository
        Output:  revealed the ownership, modifaction timestamps, file names, hidden entries, and permissons

## What I learned
    o Linux uses a hierarchical filesystem starting from the root directory '/'.
    o "/Home" stores user directories, while "~" is shorthand for my own home directory.
    o I learned how to navigate between directories using cd.
    o I learned how to list files and directories using ls and ls -la.
    o Hidden files in linux have named beginning with a period.
    o The ls -la command also displays file permissions, ownership, and modification information    