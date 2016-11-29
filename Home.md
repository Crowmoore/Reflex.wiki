# Reflex

## Overview

Reflex is a simple and fast-paced Android game where the player must hit the colored buttons in correct order, not unlike the classic Simon Says. The time interval between the given commands keeps shrinking rapidly towards the game's maximum speed. Each button makes a distinct sound on activation. Learning the sounds is a key to master the game's Hardcore mode where the player must rely on his/hers hearing and memory, as the game offers no visual indication on what button to press next. This game was created as a part of Mobile Project -course at JAMK University of Applied Sciences and it was published in October 25th 2016. Download from [Play Store](https://play.google.com/store/apps/details?id=fi.crowmoore.reflextester).

## Creator

I, Joel Kortelainen, am a 3rd year software engineering student at JAMK University of Applied Sciences. I am an enthusiastic gamer and hopefully at some point in the future I can call myself indie game developer. Reflex is my first actually published game, and it was an excellent exercise on Android Development.

## Objectives

I had 2 main objectives during this project. First was to learn as much as possible about Android Development through coding. Second was to familiarize myself to Google Play Store publishing workflow, Play Game Services and API usage as well as to services like Firebase and AdMob. I would say that these objectives were met and future Android projects should be fairly easy to get up and running.

## Target Audience

Due to the simple and casual nature of the game, the target audience includes gamers of all ages and people with competitive mindset who like to challenge themselves as well as their friends.

## Features

* Regular and Hardcore game modes
* 4 unique soundsets to choose from
* Global and social leaderboards
* 23 achievements
* 3 original tracks from A Drop A Day
* Statistics tracking e.g. highscores, games played and average reaction times

The Regular game mode consists of four colored buttons that highlight themselves one after another and plays the distinct sound linked to that button. The goal of the game is to tap the buttons in correct order, as long as possible. The time interval between the highlight decrements evenly towards a set point which is considered the maximum speed of the game. The first incorrect tap ends the game and displays a score dialog with information like score, average reaction time and the number of taps.

The Hardcore mode utilizes the same gameplay mechanics but without any visual output. All buttons are the same and the only indication of what button to press is the distinct sound that each button makes. The maximum speed in Hardcore is slightly slower than in Regular mode, but it is still an extreme challenge.

The available soundsets are Frequencies, Farm Animals, Vinyl Drums and Grand Piano. The sounds for the sets were collected from different royalty free soundpacks found around the internet.

The 3 music tracks are from an artist called A Drop A Day who advertised his music on Reddit and urged developers to use his music on their games free of charge. In order to give the artist the credit they deserve, the song that is currently playing is displayed at the bottom of the main menu and also mentioned in the Reflex's Google Play Store page. You can check out his work at his [Soundcloud page](https://soundcloud.com/adrop_aday).

Achievements and leaderboards for this game were implemented with Google Play Game Services API.

Admob is my preferred ad provider. I tried to find a spot for the ad that would be as unobtrucive as possible. And I believe I achieved that by showing it at the bottom part of the screen during gameplay. There should be no rage inducing misclicks.

## Tools

* Android Studio 2.2 for development
* Inkscape 0.91 for graphical assets
* Gimp 2.8.16 for Google Play Store promotional images
* Audacity 2.1.0 for audio editing

## Dependencies

* appcompat-v7 25.0.0 for supporting older Android versions
* play-services 9.8.00 for achievements and leaderboards
* multidex 1.0.1 for handling the 64k method limit of Android app build architecture
* firebase-ads 9.6.1 for AdMod ads
* firebase-core 9.6.1 for Firebase Analytics functionality
* Vector Drawables library for SVG graphics support
* BaseGameUtils support library to easily manage Google API client connections

## Graphics

I decided to use SVG graphics in this project mainly because I figured it would be a more straightforward process to import graphics for different screen sizes and resolutions. This turned out to be a good solutions as I could create the graphics in Inkscape and from Android Studio I could import the said graphics in different sizes without any loss in quality.

## Support

Minimum Android version for Reflex to work is Android 4.1 Jelly Bean. I did notice some minor graphical glitches with the versions older than Android 5.0 Lollipop, probably due to the usage of SVG graphics, but nothing game breaking. The easy way out would have been to set the minimum required version to Android 5.0 Lollipop, but as there are still a huge amount of 4.X devices out there I wanted to include them in hopes for a larger possible user base.

## Storing data

The player statistics and settings are stored in the devices Shared Preferences. So if the player uninstalls the game they will lose that data, but the achievement and leaderboard data will be available as those are stored in the Google Play Game Services. There was an option to use the free database provided by Firebase but I never got around to implement it as I figured that the data was not crucial in any way.

## Class Diagram

<img src="http://i.imgur.com/rXXJxUv.png" alt="UML diagram">

## Screenshots

|Main menu|Statistics|Regular mode|
|---------|----------|------------|  
|<img src="https://lh3.googleusercontent.com/WZA94jigiF4jc9F0OC37ogjWCqnyS0Cm3E01L_l38zR_b2oNWT9iDeKUphRvbm105BY=h900-rw" width="200" alt="main menu">|<img src="https://lh3.googleusercontent.com/49IvZVKRVk-Lo_BxzELIdfOeS3zHwfVKM1exmfXrYlPRBwI6LKtDUDtnHMzNYkHCedQ=h900-rw" width="200" alt="statistics">|<img src="https://lh3.googleusercontent.com/PbsbdZf--Dp63v82IVEg2fWoS1a0aKX1qdUo60CNoZj2gfxQ7vK6I45rvxeZBJSRaA=h900-rw" width="200" alt="regular mode">|

