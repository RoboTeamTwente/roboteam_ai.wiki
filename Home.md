# Welcome to the roboteam_ai wiki!

###  Setting up Google Test *
If you want to run tests, please install and build gtest using the following instructions:

`sudo apt install libgtest-dev cmake` <br>
`cd /usr/src/gtest`<br>
`sudo cmake CMakeLists.txt`<br>
`sudo make`<br>
`sudo cp *.a /usr/lib`<br>
`cd /usr/src/gmock`<br>
`sudo cmake CMakeLists.txt`<br>
`sudo make`<br>
`sudo cp *.a /usr/lib`<br>

(https://stackoverflow.com/questions/28869319/cannot-find-lgtest-when-setting-up-google-test) <br>
\* You can follow similar steps for google mock, should you need it