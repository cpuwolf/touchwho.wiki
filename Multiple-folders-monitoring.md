tips starting from 3.0 and above

monitor the current folder, but exclude:

* folder1 
* folder2 
* folder3

and exclude the current folder

* .


find . -maxdepth 1 -type d -not -name folder1 -not -name folder2 -not -name folder3 -not -path . | xargs touchwho