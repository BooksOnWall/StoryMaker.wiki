There are a lot of way to run StoryMaker in Desktop applications 

# How to create your desktop application : 

## with nativefier 
```
$ sudo npm i nativefier -g 
$ nativefier storymaker.booksonwall.art
    cd books-on-wall-story-maker-your-distrib
    ./books-on-wall-story-maker
    

```
on mac os catalina
```
tom@MiniI5 build % nativefier https://storymaker.booksonwall.art

Preparing Electron app...

Converting icons...

Packaging... This will take a few seconds, maybe minutes if the requested Electron isn't cached yet...
Packaging app for platform darwin x64 using electron v11.1.1

Finalizing build...
App built to /Users/tom/Documents/build/Books On Wall Story Maker-darwin-x64 , move it wherever it makes sense for you and run the app bundle.
```


## with react-gtk 
https://github.com/clayrisser/react-gtk
```
brew install gtk3 
```

install Storymaker
```
git clone https://github.com/BooksOnWall/StoryMaker.git && cd StoryMaker 
yarn add @react-gtk/binding
```


## with Proton Native 
https://proton-native.js.org/


# with react native

## with react-native-windows
https://microsoft.github.io/react-native-windows/

## with react-native-macos
https://microsoft.github.io/react-native-macos/

## with react-native-web
https://github.com/necolas/react-native-web 

## with react-native-desktop
https://github.com/status-im/react-native-desktop-qt


## width Tauri
https://tauri.studio/en/