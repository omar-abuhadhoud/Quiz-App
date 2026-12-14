# Quiz App

A small Flutter quiz game. You enter your name, pick
a difficulty, answer ten multiple-choice questions against a timer, and see your
score next to everyone who has played in the same session.

## What it does

- Four ways to play: Easy, Medium, Hard, or Mix. Mix gives you 3 random Easy,
  3 random Medium and 4 random Hard questions. A Random button picks one of the
  four for you.
- Each question has a countdown: 12 seconds for Easy, 9 for Medium, 6 for Hard.
  When it runs out, the quiz moves on to the next question.
- A correct answer is worth 1, 2 or 3 points depending on its difficulty. The
  screen shows how many you've got right and your total points as you go.
- At the end, a scores screen lists every player's name and score from the
  current session. "Play Again as Another User" starts over and keeps the list.
- Back navigation is disabled during a quiz so you can't go back and change answers.

The questions are simple general knowledge and math (capitals, arithmetic,
basic derivatives and integrals), 10 per level.

## How it's built

Plain Flutter with StatefulWidgets and a `Timer` for the countdown. The questions
are hard-coded in `lib/Questions_Database.dart`. Scores are passed between screens
as a list and kept in memory only, so they're gone when you close the app.

## Running it

The entry point is `lib/Home_Page.dart` (there is no `lib/main.dart`), so pass it
to `flutter run`:

    flutter pub get
    flutter run -t lib/Home_Page.dart
