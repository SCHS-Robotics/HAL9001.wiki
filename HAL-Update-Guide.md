# How to Update HAL
1. Check the latest version of HAL on the github repository by going to the releases section.
2. Go to android studio and open your HAL program.
3. Navigate to the Android view tab on the top left and change it to **project** view.

![](https://i.stack.imgur.com/20SIg.png)

4. Navigate to your teamcode build.release.gradle file and change this line: **```implementation 'org.hal9001:hal9001:x.x.x'```** to the reflect the latest version of HAL (**x.x.x represents the version number**).
5. Connect to wifi and click the green hammer on the top left side of the screen on android studio. (or press the green arrow to download the code to the phone, either works).
6. Celebrate! You updated HAL!