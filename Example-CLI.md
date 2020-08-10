# Linux Command Interface - Example
This page will use to note the author about daily command execution. 
***

## tar
Example:

- `tar -tf file.gzip` : list content of gzip
- `tar -cf file.zip filename1.txt filename2.png` : create a gzip file
- `tar -czf file.zip filename1.txt filename2.png` : create a compressed gzip file
- `tar -czf test.gzip --exclude test.gzip *` : archive all files in current directory
- `tar -xf test.gzip` : extract the gzip file
- `tar -xf test.gzip -C extract/` : extract gzip file to the destination folder

## echo
Example:
```
NAME="lukman"
echo $NAME
echo "Hi $NAME"
echo "Hi ${NAME}"

echo "I'm in `pwd`"
echo "I'm in $(pwd)"
```

## if
Example: 
```
# inline if - check value $string is zero
if [[ -z "$string" ]]; then echo "String is empty"; fi
>> String is empty
if [[ -z "$NAME" ]]; then echo "String is empty"; else echo "There is a value in $NAME variable"; fi
>> There is a value

# inline if - check value $NAME is non-zero
if [[ -n "$NAME" ]]; then echo "There is value, the value is $NAME"; fi 
>> There is value, the value is lukman
if [[ -n "$string" ]]; then echo "There is value, the value is $NAME"; else echo "There aren't value in variable $string"; fi
>> There aren't value in variable 

# inline if - check file is exist
touch file1.txt
if [[ -a "file1.txt" ]]; then echo "File is exist"; fi
>> File is exist
if [[ -a "file2.txt" ]]; then echo "File is exist"; else touch file2.txt; fi
>> 
if [[ -a "file2.txt" ]]; then echo "File is exist"; else touch file2.txt; fi
>> File is exist

# inline if - check directory is exist and create a directory, if doesn't exist
mkdir dir1
if [[ -d dir1 ]]; then echo "Directory is Exist"; fi
>> Directory is Exist
if [[ ! -d dir2 ]]; then mkdir dir2; fi
>>
```
Ref: [Bash-Beginners-Guid](http://tldp.org/LDP/Bash-Beginners-Guide/html/sect_07_01.html)

## function
Example:
```
getname(){
  echo "lukman"
}

echo $(getname)
echo "My name is $(getname)"
```

## Brace Expansion
Example:
```
# create multiple files
touch {file1,file2}.txt
touch file{1..20}.txt
```

## Grep
Ref:
- https://www.softwaretestinghelp.com/grep-command-in-unix/
