## Day_02_File Permission
***In this hands-On we will learn about the following things:***

File Permission in linux
- Using  absolute way
- Using  symbolic way 

## Problem Statement

- Create a file with your first name.
- Ensure that file can only be modified by you
- Now update the capability where a set of trusted people can read & modify the file but not execute it
- As a last step let any user to read the file
- Solve above with both absolute and symbolic way

## Absolute 
Create a file with your first name.
```
touch <your_first_name>
```
Output:
```
touch firstname
ls -l
-rw-rw-r-- 1 opstree opstree 0 Aug 10 00:37 firstname
```
Now to ensure this  file can only  modified by you,means only file onwer should have write permission.

 Execute the below command
```
chmod 600 firstname
```
Output:
```
chmod 600 firstname
ls -l
-rw------- 1 opstree opstree  0 Aug 10 00:37 firstname

```
Now update the file permission so that trusted people can read and modify  this file but not execute it .

Execute the below command
```
chmod 660 firstname
```
Output :
```
chmod 660 firstname
ls -l
-rw-rw---- 1 opstree opstree  0 Aug 10 00:37 firstname
```
Now at the last update the file permission of this file such that any user can read it.

Execute the below command:
```
chmod 664 firstname
```
Output :
```
chmod 664 firstname
ls -l
-rw-rw-r-- 1 opstree opstree  0 Aug 10 00:37 firstname
```
Delete the file using following command:

```
rm firstname
```
## Symbolic 
Create a file with your first name.
```
touch <your_first_name>
```
Output:
```
touch firstname
ls -l
-rw-rw-r-- 1 opstree opstree 0 Aug 10 01:03 firstname
```
Now to ensure this  file can only  modified by you,means only file onwer should have write permission.

 Execute the below command
```
chmod u=rw,go-w firstname
```
Output:
```
chmod u=rw,go-w firstname
ls -l
-rw-r--r-- 1 opstree opstree  0 Aug 10 01:03 firstname

```
Now update the file permission so that trusted people can read and modify  this file but not execute it .

Execute the below command
```
chmod g=rw,o-r firstname
```
Output :
```
chmod g=rw,o-r firstname
ls -l
-rw-rw---- 1 opstree opstree    0 Aug 10 01:03 firstname
```
Now at the last update the file permission of this file such that any user can read it.

Execute the below command:
```
chmod a+r firstname
```
Output :
```
chmod a+r firstname
ls -l
-rw-rw-r-- 1 opstree opstree  0 Aug 10 01:03 firstname
```
Delete the file using following command:

```
rm firstname
```
