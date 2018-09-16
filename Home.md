Welcome to the psgg-cpp-sample wiki!

# Environment

* Windows 10
* SYN-G-GEN
* MinGW 

# How to make "m0" sample

## 1. Execute SYN-G-GEN and create a new state machine.

(1) Select C++ STARTER KIT.  
(2) Set the state machine name to "TestControl".  
(3) Set the document folder to "c:\hoge\doc".  
(4) Set the source folder to "c:\hoge".  
(5) Create!  

## 2. Copy reference files and check if it works.

(1) Copy psgg-cpp-sample/reference/make.bat to c:\hoge   
(2) Copy psgg-cpp-sample/reference/test.cpp to c:\hoge  
(3) Double-click "make.bat" in c:\hoge then the batch shows "Hello!..." as result of compiling and running.  

![](https://raw.githubusercontent.com/NNNIC/psgg-cpp-sample/master/wiki/1st.PNG)

## 3. Create states

(1) S_PRINT

![](https://raw.githubusercontent.com/NNNIC/psgg-cpp-sample/master/wiki/s_print.PNG)

(2) S_INPUT

![](https://raw.githubusercontent.com/NNNIC/psgg-cpp-sample/master/wiki/s_input.PNG)

(3) S_YES

![](https://raw.githubusercontent.com/NNNIC/psgg-cpp-sample/master/wiki/s_yes.PNG)

(4) S_NO

![](https://raw.githubusercontent.com/NNNIC/psgg-cpp-sample/master/wiki/s_no.PNG)

(5) Connect

![](https://raw.githubusercontent.com/NNNIC/psgg-cpp-sample/master/wiki/state.PNG)

## 4. Result

![](https://raw.githubusercontent.com/NNNIC/psgg-cpp-sample/master/wiki/result.PNG)
