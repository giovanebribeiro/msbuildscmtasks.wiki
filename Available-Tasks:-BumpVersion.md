# Available tasks: BumpVersion

BumpVersion is a task to update the "AssemblyVersion" property of AssemblyInfo.cs file. For Microsoft, the version number is composed by four elements, on format: MAJOR.MINOR.PATCH.BUILD. BumpVersion also supports the [semver](http://semver.org/) pattern.

## Examples:
```xml
<!--
Assuming an Initial version of 1.0.0 (semver pattern)
-->
...
<Import Project = "$(MSBuildProjectDirectory)\MSBuild.SCM.Tasks.Targets"/>

<BumpVersion Option="patch" AssemblyInfoPath="$(MSBuildProjectDirectory)\GeneralAssemblyInfo.cs"/> <!-- Result: 1.0.1 -->
<BumpVersion Option="minor" AssemblyInfoPath="$(MSBuildProjectDirectory)\GeneralAssemblyInfo.cs"/> <!-- Result: 1.1.0 -->
<BumpVersion Option="build" AssemblyInfoPath="$(MSBuildProjectDirectory)\GeneralAssemblyInfo.cs"/> <!-- Result: 1.1.0 (because ShowBuild is false)-->
<BumpVersion Option="build" ShowBuild="true" AssemblyInfoPath="$(MSBuildProjectDirectory)\GeneralAssemblyInfo.cs"/> <!-- Result: 1.1.0.1-->
<BumpVersion Option="major" AssemblyInfoPath="$(MSBuildProjectDirectory)\GeneralAssemblyInfo.cs"/> <!-- Result: 2.0.0-->

...
```

## Parameters

### AssemblyInfoPath
Path to AssemblyInfo.cs file. This is the only required parameter.

### Option
Bump Option. Each option increments the corresponding field and restart the other minor fields. Can be:

* build
* patch (default option)
* minor
* major

### ShowBuild
Flag to show build field on verison number (Default: false)