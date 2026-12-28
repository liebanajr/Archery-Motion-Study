# ArrowSense
iOS and watchOS app that records an archer's motion during practice and stores the data in the cloud. That data will be used for development of the upcoming Shots app.

## State, December 2026

ArrowSense collected the recordings the Shots model is trained on (December 2019 to January
2021). Its job is now done by the recorder inside the Shots watch app
(`shots/Packages/ShotsMotion`, `MotionRecorder`), which fixes what made these recordings hard
to use: it stores the sensor's own clock, one file per session, how the watch was worn, and
marks for ends and corrections.

**The project does not build right now.** `Archery Motion Study.xcodeproj` again points at the
two library projects in `../libraries` (`shots-workout-manager`, `swift-utils`); those paths
were the only change made here. The build still fails with "Unable to resolve build file …
missing target" for six framework references that were already stale in the last commit of
2023. Fixing them takes a few clicks in Xcode: remove the red framework entries under
Frameworks in both targets and add `ShotsWorkoutManager` and `SwiftUtils` again from the
sub-projects.

