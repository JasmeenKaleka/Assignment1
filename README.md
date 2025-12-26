# Assignment1
Devops course on Tutedude

Linux Assignment – Basic Linux Commands
This document contains solutions to a Linux assignment covering essential Linux commands such as file and directory management, viewing file contents, searching patterns, compression, downloading files, permission handling, and environment variables.
1. Creating and Renaming Files/Directories
Commands Used:
mkdir test_dir
cd test_dir
touch example.txt
mv example.txt renamed_example.txt

Explanation:
A directory named test_dir is created. An empty file example.txt is created inside it and then renamed to renamed_example.txt using the mv command.
2. Viewing File Contents
Commands Used:
cat /etc/passwd
head -n 5 /etc/passwd
tail -n 5 /etc/passwd

Explanation:
The cat command displays the entire file. The head command shows the first five lines, and the tail command shows the last five lines of the file.
3. Searching for Patterns
Command Used:
grep "root" /etc/passwd

Explanation:
The grep command searches for and displays all lines containing the word 'root'.
4. Zipping and Unzipping Files
Commands Used:
zip -r test_dir.zip test_dir
unzip test_dir.zip -d unzipped_dir

Explanation:
The zip command compresses the directory and unzip extracts it into a new directory.
5. Downloading Files
Command Used:
wget https://example.com/sample.txt

Explanation:
The wget command downloads a file from the internet.
6. Changing File Permissions
Commands Used:
touch secure.txt
chmod 444 secure.txt

Explanation:
The file secure.txt is created and permissions are set to read-only for all users.
7. Working with Environment Variables
Commands Used:
export MY_VAR="Hello, Linux!"
echo $MY_VAR

Explanation:
An environment variable is created and its value is displayed.


