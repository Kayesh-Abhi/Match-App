# Memory matching in Swift and UIKit

An iOS practice project in which the player uncovers pairs of cards before a countdown expires. Each round draws eight distinct faces, creates a pair for each one and shuffles the resulting 16 cards.

## Follow a turn in the source

1. [CardModel.swift](MatchApp/MatchApp/CardModel.swift) generates the shuffled deck. [Card.swift](MatchApp/MatchApp/Card.swift) stores the face and match state of a single card.
2. [ViewController.swift](MatchApp/MatchApp/ViewController.swift) supplies the collection view, remembers the first selection and compares it with the second. It checks for a win or a timeout.
3. [CardCollectionViewCell.swift](MatchApp/MatchApp/CardCollectionViewCell.swift) animates flips and removes matched cards from view. [SoundManager.swift](MatchApp/MatchApp/SoundManager.swift) plays the bundled sound effects through AVFoundation.

## Open the project

On macOS, open `MatchApp/MatchApp.xcodeproj` in Xcode, select an iPhone simulator and run the app. The images and sounds are bundled with the project.

To check the game manually, reveal two different faces, find a matching pair and let the timer expire in a fresh game. The repository contains no automated tests for deck generation, matching or the countdown.
