# Swift iOS App Coursework

I worked through these Swift and UIKit projects while taking Dr. Angela Yu’s Complete iOS App Development Bootcamp. This repository collects ten small iPhone apps and interface exercises, plus a Swift playground.

## Projects

| Project | What it demonstrates |
| --- | --- |
| [Quizzler](Quizzler-iOS13/) | True-or-false quiz with answer feedback, scoring, and progress. |
| [Destini](Destini-iOS13/) | Interactive story with choices that lead to different scenes and endings. |
| [EggTimer](EggTimer-iOS13/) | Countdown with three doneness presets, a progress bar, and an audio alarm. |
| [Xylophone](Xylophone-iOS13/) | On-screen keys that play bundled notes using AVFoundation. |
| [Dicee](Dicee-iOS13/) | Randomizes the faces of two dice when the user taps Roll. |
| [Magic 8 Ball](Magic-8-Ball-iOS13-master/) | Selects a random answer image. |
| [AutoLayout](AutoLayout-iOS13/) | Storyboard constraints for positioning interface elements. |
| [Calculator Layout](Calculator-Layout-iOS13/) | A calculator keypad layout built with storyboards. |
| [I am Poor](I%20am%20Poor/) and [I am Reach](I%20am%20Reach/) | Two introductory screens built with text and images. |
| [MyPlayground](MyPlayground.playground/) | A short exercise in Swift string interpolation. |

## Run locally in Xcode

Use a Mac with a compatible version of Xcode and an installed iOS Simulator runtime. The apps use Swift 5, UIKit, and Apple frameworks. The repository does not require CocoaPods or remote Swift packages. [Apple’s Xcode system requirements](https://developer.apple.com/xcode/system-requirements)

1. Clone the repository and open an individual Xcode project. For Quizzler, run:

   ```sh
   git clone https://github.com/DiegoHuesos/swift-ios-app-coursework.git
   cd swift-ios-app-coursework
   open Quizzler-iOS13/Quizzler-iOS13.xcodeproj
   ```

2. Select the app scheme and an iPhone Simulator in the Xcode toolbar. Install an iOS Simulator runtime from Xcode Settings if needed.
3. Press **⌘R** to build and run. For a different app, open its own `.xcodeproj`. For the Swift exercise, open `MyPlayground.playground` in Xcode and run the code to view the console output.

Eight projects declare a deployment target of iOS 13.0. **I am Poor** and **I am Reach** declare iOS 16.2. If your version of Xcode flags an older deployment target, select a supported version in the project’s build settings. The settings were verified from source. Builds and simulator behavior still need to be tested on a Mac.

## Featured demos

**Quizzler** is the first choice for screenshots. Capture the opening question and a later question with the updated score and progress bar. **Destini** is a second option. Capture a choice and the scene that follows it.
