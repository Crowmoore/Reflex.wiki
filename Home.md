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

## Screenshots

|Main menu|Statistics|Regular mode|
|---------|----------|------------|  
|<img src="https://lh3.googleusercontent.com/WZA94jigiF4jc9F0OC37ogjWCqnyS0Cm3E01L_l38zR_b2oNWT9iDeKUphRvbm105BY=h900-rw" width="200" alt="main menu">|<img src="https://lh3.googleusercontent.com/49IvZVKRVk-Lo_BxzELIdfOeS3zHwfVKM1exmfXrYlPRBwI6LKtDUDtnHMzNYkHCedQ=h900-rw" width="200" alt="statistics">|<img src="https://lh3.googleusercontent.com/PbsbdZf--Dp63v82IVEg2fWoS1a0aKX1qdUo60CNoZj2gfxQ7vK6I45rvxeZBJSRaA=h900-rw" width="200" alt="regular mode">|

## Support

Minimum Android version for Reflex to work is Android 4.1 Jelly Bean. I did notice some minor graphical glitches with the versions older than Android 5.0 Lollipop, probably due to the usage of SVG graphics, but nothing game breaking. The easy way out would have been to set the minimum required version to Android 5.0 Lollipop, but as there are still a huge amount of 4.X devices out there I wanted to include them in hopes for a larger possible user base.

## Storing data

The player statistics and settings are stored in the devices Shared Preferences. So if the player uninstalls the game they will lose that data, but the achievement and leaderboard data will be available as those are stored in the Google Play Game Services. There was an option to use the free database provided by Firebase but I never got around to implement it as I figured that the data was not crucial in any way.

## Class Diagram

<img src="http://i.imgur.com/rXXJxUv.png" alt="UML diagram">

## Testing

Testing for this game was done by selected group of alpha/beta testers. Due to the usage of Firebase, the causes for errors and crashes were extremely easy to identify and fix. When the app crashed, the stacktrace was almost immediately available in Firebase, so I just checked the crash reports regularly or when a tester reported the crash directly to me in our chat.  
Luckily I had excellent testers who were determined to break the app. Because of this, the app has not crashed once since release.

## Publishing

As I mentioned above, I went through alpha and beta stages before publishing the app. I started closed alpha test after 3 days of developing, when all the main components were in place. After I had made all the graphics and features I had planned for the game I moved it to closed beta phase. This was the phase where I tried to eliminate the remaining bugs and errors. When no more crashes were being reported, I thought "well I guess this is it then" and released the app.  
I made 1 small change after the release when a user reported that he could not see a certain button in one of the dialogs. I tried to reproduce the issue with emulators, but to no avail. So I made a small layout change that fixed the issue. I haven't had any error reports after that.

## Problems encountered during development

Main thing that caused some hair loss during development was the support for different screen sizes and resolutions. I think I spent a good 20-25 work hours figuring the correct way to support different devices. I ended up making 4 custom layouts that seemed to work in most of the devices I emulated. But in my opinion it's pretty much impossible to make sure the app works in every single Android device in the supported API range.  

Another thing that took some time to figure out was the API client. I tried a number of different approaches to get the client to behave as expected in different parts of the app. I ended up making a singleton class that would hold an instance of the API client across the application. This approach seemed to work extremely well, the user is logged in during startup, the client instance is managed by the singleton class and called when necessary.

## Time investment

|Week|Topic|Hours|
|----|-----|-----|
|39|Main activity, game activities, options and logics behind them|30|
|39|Simple placeholder graphics and sounds|3|
|40|Google and Firebase API implementation.|15|
|40|Vector graphics support. Creating the graphics, including graphics for leaderboards and first batch of achievements|8|
|40|Leaderboards and achievements implementation|10|
|40|Started closed alpha program and invited testers|5|
|40|Scoring system revamp. Separate classes for scores, achievement managing and reaction time calculations|15|
|41|Bug smashing and code cleanup|10|
|41|Ensured sufficient error handling is in place. Beta phase started|8|
|41|Tried to compose music, but after realizing (once again) that I suck at it, contacted an actual artist|15|
|42|Support for different screen sizes and resolutions. Bug fixes and cleanup|30|
|43|Final fixes and release|5|

Total time invested ~154 hours.

## Final words

I'm extremely happy of how the app turned out. Reflex has been, at the time of writing, out for about a month and it hasn't crashed once. So that's a good sign in my books. Taken that I started working on Reflex after just 3 weeks of Android programming, there were lots and lots of learning involved. If I would choose to create this app again, I think the time investment would be about a third of what it was the first time around.  
Developing Reflex was mainly a very fun process and I think I'm going to continue developing games for Android. But next time I think I'm going to take the Unity approach, just to see how much it differs from what I've been used to.

