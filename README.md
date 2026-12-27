
# DashQuest: Algebra Adventures

_Cross-platform iOS/Android mobile application built with Flutter, Flame 2D, and Firebase for FBLA Mobile Application Development 2025_

_App awarded 3rd in Texas, presented at Nationals._

https://github.com/user-attachments/assets/514e6c06-8f5f-431b-8867-e1cfbf9a090b

### Background & motivation

Growing up doing daily math practice -- from completing the Kumon math program years ahead of grade level to tutoring younger students in math and mentoring beginner coders through clubs and outreach initiatives -- I noticed firsthand the extent to which early mastery of math concepts shapes students' persistence in studying STEM.

Yet national data, including 2023 TIMSS and NCES assessments, shows a 27-point decline in U.S. eighth-grade math scores since 2019. One major contributor to this is the style of existing traditional math: static, isolated, lacking immediate feedback, and lacking obvious applications.

Alongside community-driven software like VolunteerHub and hands-on WiCS+ workshops aimed at lowering barriers to STEM, our team built DashQuest by grounding app design in _motivation_ and _cognitive psychology_. Drawing on Deci and Ryan's Self-Determination Theory and Csíkszentmihályi's Flow State, we moved away from traditional worksheet-style drills. Instead, DashQuest pairs bite-sized Algebra 1 modules with real-time, progressive space-themed arcade missions so the challenge scales progressively with player skill. Furthermore, guided by Sailer and Homner's 2020 meta-analyses showing that narrative-driven learning, immediate feedback loops, and peer competition measurably improve cognitive and motivational outcomes, we integrated XP progression, daily streaks, and an intergalactic leaderboard.

### How it works

Built in Dart using the Flutter SDK, the Flame 2D game engine, and Firebase, the app follows a modular Model-View-Controller (MVC) design:

##### 1. Authentication & cloud data storage

Relevant files: _auth_service.dart, firebase_options.dart, screen_sign_up.dart_

* [Firebase Auth](https://firebase.google.com/docs/auth) handles account creation and login with features such as randomized UIDs, hashed passwords, and password complexity rule enforcement.
* [Cloud Firestore](https://firebase.google.com/docs/firestore) syncs our users' profiles, including accumulated XPs, high scores, accuracy stats, and which levels they have unlocked. Firestore rules restrict read/write access to signed-in users.

##### 2. Difficulty-progressing algebra lessons

Relevant files: _lesson_plan_1.dart, lesson_plan_5.dart, screen_map.dart_

- Our **structured modules** include five Algebra 1 lessons covering variable operations, single-variable inequalities, and quadratic equations.
- Each lesson includes **self-checked practice**: worked examples and interactive mini-quizzes with toggle-able solutions for students to test their understanding before they launch a timed mission.

##### 3. Flame 2D arcade gameplay (game.dart, main.dart)

- Powered by FlameGame, players steer a spacecraft across scrolling starfields and asteroid belts, solving algebra prompts under time pressure while collecting bonus XP coins.
- Post-mission stats summarize mission accuracy, questions answered, and XP earned.
- Leaderboard milestones can be shared via share sheets, fueling friendly competition and pride at math achievements!

### Repository structure

  |File|Contents|
  |:---|:---|
  |docs/ | FBLA presentation slides & planning/compliance portfolio|
  |main.dart | App entry point, routing, & theme configuration|
  |auth_service.dart & firebase_options.dart | Firebase Auth wrapper & backend setup|
  |screen_sign_up.dart | Account registration & input validation|
  |screen_map.dart | Student dashboard, XP stats, & level unlock map|
  |screen_share.dart | Intergalactic leaderboard & native share integration|
  |game.dart | Flame 2D rocket game loop, collision detection, & scoring|
  |lesson_plan_1.dart - lesson_plan_5.dart | Interactive Algebra 1 lesson modules|
  |pubspec.yaml, AndroidManifest.xml, build.gradle.kts | Dependencies & platform build configs|

### Running the project locally

1. Install the Flutter SDK and configure an Android emulator, iOS simulator, or physical device.
2. Clone the repository and fetch dependencies:

    git clone https://github.com/SahanaMango/DashQuest
   
    cd DashQuest
    
    flutter pub get

4. Add your google-services.json (Android) or GoogleService-Info.plist (iOS) if connecting to a custom Firebase instance, then launch with flutter run.

### Team & acknowledgments

- Team MathTrix (LASA, Austin, TX): Built collaboratively by Sahana Ranganathan, Adya Sastry, and Gargi Pandey for the 2025 FBLA Mobile Application Development competition.
- My contributions: Performed the initial research and app conceptualization, developed the tech stack and modular code layout, served as Backend Developer (implementing Firebase Authentication, Firestore real-time stats and level-unlock synchronization, database security rules, and dashboard data binding), and conducted cross-platform testing.
