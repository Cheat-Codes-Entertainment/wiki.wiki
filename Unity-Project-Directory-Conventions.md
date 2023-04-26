Consistency in how we structure our directories within and between projects is important so that many people can contribute to a project and know where to find what they're looking for.

We aim to maintain the same directory structure across all our projects to help keep us organized.

Additionally, there are some Unity conventions that need to be maintained in order for some assets to be accessible to game code.

# High Level Structure

## Unity Structure
If you've used Unity a bit, you're probably used to seeing a top-level `Assets` directory, and within that, some folders for non-script related content, then a `Scripts` directory for all the code in the project.

Something like this:
- Assets
  - Scripts
  - OtherStuff

> **We do `not` use this convention**

The reason we don't use this convention is because not all code and assets for a project are really specific to that game. We would like somewhere to put things when we think it could be shared by other projects.

> Why not just make all of the shared code into packages then?
Because it's not always clear what the packages look like while you're creating new content, and that could slow development down significantly once you're dealing with separate repos and release versioning, etc...

Instead, if things are organized such that they can *become* a package in the future, it makes it much easier to so when we're ready.

## Our Structure
We still maintain the top level `Assets` directory, but directly below that will be directories for individual modules.

One of those directories will be a module for the game project and named with the project title, for example:
- Assets
  - SomeSharedModule
  - SomeOtherSharedModule
  - YetAnotherSharedModule
  - MuffinFactory

This allows us to put game code that is specific to this project *and this project only* into the game module.

### Anatomy of a Module
Each module directory is broken into three parts:
1. Editor
2. Runtime
3. Tests

#### Editor
The `Editor` assembly houses assets that should only be used for development within the Unity editor.
> Editor assets are **NOT** shipped with a build, so no production assets should live here

If you're considering adding something to the `Editor` assembly ask yourself:
> Is this a tool that we're using internally?

#### Runtime
This is the main shippable directory and is where the majority of assets will live for a module. This directory houses scripts and content that will be packaged up with a build of the project.

The layout of the `Runtime` directory is as follows:
- Resources
- Scenes
- `Other Non-Script Asset Directories...`
- Scripts
  - Behaviors

> `Resources` is a special directory we will discuss later in this article

**All** Scripts should live in the `Scripts` directory and sub directories and should not live anywhere higher in the hierarchy.

#### Tests
This module is where automated tests will live. Writing tests to build confidence in our classes and objects is imperative for the long-term success of development and prevents whack-a-bug scenarios as the project progresses.

Test directories are broken up into two sub-modules
- EditMode
- PlayMode

This is a Unity requirement because there are two different types of tests that can be created:
- EditMode - *Tests that do not require a scene, and do not need to construct game objects*
- PlayMode - *Tests that need to be able to spawn objects and tick a scene*

More on testing will be added in its own wiki article, and for now, we'll just focus on the structure of the module.

## Unity Special Directories
There are a few directories that Unity has special behavior for, and requires to exist with certain conventions.

### Singleton Directories
There can be only one of these directories, and they must live in the top level outside of any modules:

- Editor Default Resources
- Gizmos
- Standard Assets
- Streaming Assets

For now, this is considered an advanced topic and there's no need to worry about how these work. The main point at the moment is to avoid naming any of your folders inside modules with the same name as any of these so that we don't have naming clashes.

### The `Resources` Directory
The `Resources` directory is a special directory in Unity that allows game code to easily access assets using `Resources.load('some_resource_path')`.

There can be multiple `Resources` directories and Unity will automatically look in each one when considering the path to the resource.

Thus, we have a `Resources` directory in each `Runtime` directory of our modules.

> Shouldn't we be using Addressable packages instead of resources?

Most likely, yes. But we are not there yet in our projects, so we will continue to use resources until we're ready to package up assets into bundles.

[Read more about the Resources folder...](https://docs.unity3d.com/Manual/BestPracticeUnderstandingPerformanceInUnity6.html)

# Examples
Here are some examples from the current directory structure of the `Muffin Factory` project:

## Top Level
Illustrates how each directory under the main `Assets` folder is its own module:

![toplevel](https://user-images.githubusercontent.com/71674588/234593766-50bac931-93b7-486d-a30e-6dfb7ed644b5.JPG)

## Core Module
The structure of the `CCECore` module:

![CCECore](https://user-images.githubusercontent.com/71674588/234594046-dbe3a59a-bbc5-4acc-8a08-224eea60b037.JPG)

## Subtask Module
The structure of the `Subtask` module. This should look very similar to the core module:

![SubtaskModule](https://user-images.githubusercontent.com/71674588/234594179-206b08d6-20dd-4fd6-b217-f3d24252a036.JPG)

## Main Game Module
This is the main `Muffin Factory` game module, which contains many more directories, but still holds the discussed conventions:

![MainGameModule](https://user-images.githubusercontent.com/71674588/234594341-3993697b-cbbb-488a-bb3b-faa81cde1950.JPG)

# Cheat Sheet
TLDR; use this cheat sheet as a quick reference for our directory structures:

```
////////////////////////////////////////////////////////////////
Unity Reserved Folder Names:
    * Can have multiple in different directories
    ** Only one and must be located directly in Assets
    
////////////////////////////////////////////////////////////////
The basic idea is to maintain the exact same directory structure across all packages. That structures is to keep most folders and assets out of the "Assets" folder and separate them into individual core logic folders that each contain a Runtime, Editor, and Tests directory.

Project
    Assets
        CCEPackage
            Runtime
            *Editor
            Tests
            
Within those directories we also try to maintain parity of folder structure between all other packages and sibling folders. That could look like this:

Project
    Assets
        CCEPackage
            Runtime
                Animation
                Input
                Scenes
                Scripts
                *Resources
            *Editor
                Scripts
                *Resources

////////////////////////////////////////////////////////////////
Some Examples:

Project
    Assets
        **Editor Default Resources
        **Gizmos
        **Standard Assets
        **StreamingAssets
        CCECore
            Runtime
                Scripts
                    CCECoreRuntime.asmdef
                    Behaviors
                        CCEBaseBehavior.cs
            *Editor
                Scripts
                    CCECoreEditor.asmdef
            Tests
                CCEBaseBehavior_Test.cs
        MuffinFactory
            Runtime
                Animation
                Input
                Scenes
                Scripts
                    MuffinFactoryRuntime.asmdef
                    Behaviors
                        BoxBehaviorBase.cs
                    Interfaces
                        BoxInterface.cs
                    ScriptableObjects
                        BoxMovementSettings.cs
                *Resources
                    Prefabs
                        Box.prefab
                    ScriptableObjects
                        BoxMovementSettings.asset
            *Editor
                Scripts
                    MuffinFactoryEditor.asmdef
                *Resources
            Tests
                Boxes_Test.cs
    Packages
////////////////////////////////////////////////////////////////

```


