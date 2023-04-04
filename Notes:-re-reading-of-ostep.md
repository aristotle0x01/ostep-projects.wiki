## chap5 process api
1. fork & exec
* child exectues after fork, not start from main
* child exectues after fork, but before exec, thus preparing the env for shell

## chap6 limited direct execution
on how _**context switch**_ is done in os, very important
* limit access -> system call
![image](https://user-images.githubusercontent.com/2216435/229745579-1fbec3f4-9754-4f2d-9305-5bf2f862c893.png)
* limit exe time -> schedule
![image](https://user-images.githubusercontent.com/2216435/229751577-2d1a5d54-ef59-4b23-9524-84e5361d20e2.png)

