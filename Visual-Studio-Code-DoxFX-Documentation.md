# Summary

This is my research into using DocFX to document my projects online and reference in Visual Studio.

# Results

Adding VS Nuget Package (see [below](#getting-started-with-docfx)) [[below|#getting-started-with-docfx]] doesn't generate useful documentation, but does change how member functions shown in the editor. They are now decorated like this [[my internal link|internal-ref]] :

![DocFX Decoration](https://github.com/jimu/CwCAnimalFarm/blob/master/images/docfx_decoration.png)

## Code examples
- [How to use the XML documentation features](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/xmldoc/summary)
- [<summary> (C# programming guide)](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/xmldoc/summary)

# Internal Ref

# Journal
## Search for DocFX and Visual Studio

### [Walkthrough Part I: Generate a Simple Documentation Website](https://dotnet.github.io/docfx/tutorial/walkthrough/walkthrough_create_a_docfx_project.html)

### [Getting Started with DocFX](https://dotnet.github.io/docfx/tutorial/docfx_getting_started.html)

Use DocFX integrated with Visual Studio (step 3)

- This step instructs me to right click the project and choose Manage NuGet Package, but there is no such option for the project "Assembly-CSharp" which I assume is the project since the menu does include "close project".  However the solution does have "Manage Nu-Get Packages for Solution". So:

- Right click solution > Manage Nu-Get Packages for solution > Browse > docfx.console v2.56.1: install for Assembly-CSharp. 

- Now there's a warning: "The 'packages' element is not declared."

- Step 4. Build the project - unnecessary - installation rebuilt it
- search for _site folder. none found.  There is an index.md file that instructs me to "TODO: Add .NET projects to *src* folder and run `docfx` to generate a **REAL** *API Documentation*!"
- git status shows the following changes. I wonder if any of this is useful
>         Packages/docfx.console.2.56.1/
>         api/             empty index file
>         articles/
>         docfx.json
>         index.md
>         packages.config
>         toc.yml

manually inspect above shows they are all boilerplate files. root index.md says to visit http://daringfireball.net/projects/markdown/ for how to write markdown files.

## Search for Unity DocFX Visual Studio:
* [NormandErwan - DocFX for Unity](https://github.com/NormandErwan/DocFxForUnity)  
2020-04-14 - A simple Unity project which documentation is automatically generated and deployed online
* Unity - [Package Manager Documentation Tools](https://docs.unity3d.com/Packages/com.unity.package-manager-doctools@1.0/manual/index.html)  
This is an internal Unity tool and will not be supported. I'm not producing a package.
* Stewart L. McCready - [DocFx & Unity with GitLab CI/CD](https://stewmcc.com/post/docfx-unity-gitlab/)  
I don't use gitlab, but the first couple steps are useful