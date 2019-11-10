# How to download
## Install Android Studio (Click Image)
[![](https://www.androidpolice.com/wp-content/themes/ap2/ap_resize/ap_resize.php?src=https%3A%2F%2Fwww.androidpolice.com%2Fwp-content%2Fuploads%2F2017%2F05%2Fnexus2cee_Android-Studio-3.0-hero_thumb.png&w=728)](https://developer.android.com/studio)
## Add HAL9001 to your ftc app project
1. Download the [ftc app](https://github.com/FIRST-Tech-Challenge/SkyStone).
2. Open Android Studio.
3. If there are no projects already open, click import project, otherwise, click file, import project.
4. Download/Install/Update anything tha t android studio tells you to.
5. Go to your project's build.common.gradle file and change this code block at the bottom:
```gradle
repositories {   
    flatDir {       
        dirs rootProject.file('libs')   
    }
}
```
to this:
```gradle
repositories {
    flatDir {
        dirs rootProject.file('libs')
    }
    maven {
        url "https://dl.bintray.com/hal9001/HAL9001/"
    }
}
```
6. Right click on teamcode, then click open module settings. Set the source compatibility to java 1.8 (1.7 support is still in the works)
7. Go to your teamcode's build.gradle file and add this line to the end: 
```gradle 
implementation 'org.hal9001:hal9001:x.x.x' 
```
Where the x.x.x is the version number of HAL9001 that you are using (check releases).
8. Plug your robot controller phone into the computer and swipe down, then click where it says "USB for charging" and change it to File Transfers.
9. Copy paste the latest .so file from the

# How to Install Floobits (Optional)
1. Click file, settings, plugins
2. Click marketplace (top of the screen)
3. Search for floobits
4. Click install, then click apply.
5. Restart Android Studio.
# How to Integrate With Floobits (Optional)
## Creating the Repository
1. Setup the repository (see steps above)
2. In Android Studio, go to project view, then delete the .floo file (To enter project view click the icon on the top left that says Android and change it to project)
3. Click tools, floobits, share project publicly.
4. Enter a name for the floobits project and sign into your account if you are not already signed in.
5. Click upload entire project.
6. Go to [floobits](https://floobits.com) and set permissions for your new project.
## Joining the floobits project.
1. Install floobits (See install floobits section)
2. Make sure you are logged into your floobits account.
3. Download your team's version of the repository (with their version of the .floo file)
4. Click tools, floobits, clear cache.
5. Click tools, floobits, join project's workspace
6. Click ****OVERWRITE LOCAL****. If you click overwrite remote **YOU WILL MURDER EVERY SINGLE ONE OF YOUR PROGRAMMERS. SERIOUSLY, DO NOT CLICK OVERWRITE REMOTE UNLESS YOU REALLY UNDERSTAND WHAT YOU ARE DOING.**