The SanLite launcher attempts to enable hardware acceleration based on your operating system. If you are having hardware-acceleration issues (such as artifacting) you can disable it by following one of the instructions below.

# Table Of Contents
- [Windows](#windows)
- [All Platforms (JAR)](#all-platforms)

## Windows

### Method 1: Creating a shortcut

You can create desktop shortcut with "--mode=OFF" (without quotes) at the end of the target box. (Video below)

[![Client View](https://thumbs.gfycat.com/DamagedWealthyKoalabear-size_restricted.gif)](https://gfycat.com/DamagedWealthyKoalabear)

### Method 2: Creating .bat file

If you are on Windows using the official installer copy the text below, save as a .bat file and run.
```
start "" "%localappdata%\SanLite\SanLite.exe" --mode=OFF
exit
```

### Method 3: Starting the launcher with HW accel disabled from CMD

Run cmd.exe (Windows Key + R) and paste this into the command prompt:
```
%localappdata%\SanLite\SanLite.exe --mode=OFF
```

## All platforms (JAR)

If you downloaded the `.jar` version of the launcher, run this:

```
java -jar Location-of-SanLite.jar --mode=OFF
```