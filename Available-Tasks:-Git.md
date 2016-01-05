## Overview

A set of tasks to use git commands in MSBuild scripts.

## [GitAdd](#git-task-add)

Git add command. Add files to commit in repository.

```xml
<GitAdd All="true"/>
<GitAdd FileList="@(ListOfFilesToAdd)"/>
```

#### Parameters

##### All

File to add all files in list. Default: false

##### FileList

List of files to add. Default: all files.

## [GitAddTag](#git-task-add-tag)

Create a new tag in repository.

```xml
<GitAddTag Version="1.0.0.0"/>
<GitAddTag AssemblyInfoPath="$(MSBuildProjectDirectory)\AssemblyInfoPath.cs" TagMessage="Custom Release Message"/>
```

#### Parameters

##### AssemblyInfoPath

Path to AssemblyInfo.cs file. If this parameter is not set, The "Version" attribute is needed.

##### Version

Version number to create tag. If this parameter is not set, the "Version" attribute is needed.

##### TagPattern

Tag name pattern. Default value: "v%VERSION%". The value must contain the "%VERSION%" expression to include the version number in final string.

##### TagMessage

Tag commit message. Default value: "Release version %VERSION%.". The value must contain the "%VERSION%" expression to include the version number in final string.

## [GitCommit](#git-task-commit)

Commit changes in repository.

```xml
<GitCommit/>
<GitCommit Add="true" Message="Commit message" FileList="@(ListOfFilesToCommit)"/>
```

#### Parameters

##### Add

Flag to add files. Similar to command "git commit -a". Default: false

##### Message

Commit message. Default: "Adding new files to repo".

##### FileList

List of files to commit.

## [GitStatus](#git-task-status)

Returns the status of git repository.

```xml
<GitStatus/>
```



