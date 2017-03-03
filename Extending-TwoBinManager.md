TwoBinManager is based on a modular kernel, supporting the installation of *new components and features while it's running* - without the need for restarting the app.


## Creating a plugin

0. Set up a new Scala project, referencing [TwoBinManager-sdk](https://github.com/giancosta86/TwoBinManager-sdk) (in Maven terms, it should be a *provided* dependency)

0. Create one or more extensions, by implementing, in one or more classes, the **AnalyticsProvider**, **ProblemGenerator** or **Importer** trait

0. Assemble your JAR file and distribute it


## Installing a plugin

Users can install a JAR with plugins simply by dragging it into the *Import* rectangle within TwoBinManager's main window!^\_\_^!


## Extending analytics

To provide new analytics dimensions, you need to implement the **AnalyticsProvider** trait - or extend one of the related abstract classes - such as **FrameModeFilteringProvider** or **AverageTargetProvider**.


## Problem generators

TwoBinManager includes 2 generators - *Guillotine* and *Spectrum* - but you can create your own generators! Just implement the **ProblemGenerator** trait; the **GeneratorFxmlStage** and **GeneratorFxmlController** utility classes can be used to quickly develop a GUI generator.


## Importers

Should you define a new format for problems or solutions, you can introduce a dedicated importer by implementing the **Importer** trait or - much more easily - by extending **ProblemImporter** or **SolutionImporter**.
