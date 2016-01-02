## Overview

Changelog is a task to update the CHANGELOG.md file based on commits between the last tag and HEAD. Only works with git repositories. [Here](https://github.com/giovanebribeiro/msbuildscmtasks/blob/master/CHANGELOG.md) is an example of generated file. If the file not exists, the changelog is created. 

The commits must follow the convention of angularjs project ([link](https://docs.google.com/document/d/1QrDFcIiPjSLDn3EL15IJygNPiHORgU1_OOAqWjiDU5Y/edit))

## Examples

```xml
...
<Changelog AsssemblyInfoPath="$(MSBuildProjectDirectory)\AssemblyInfo.cs"/> <!--with default options (The AssemblyInfo file is the only required parameter)-->
<Changelog AsssemblyInfoPath="$(MSBuildProjectDirectory)\AssemblyInfo.cs" ChangelogFilePath="C:\CHANGELOG.md"/> <!-- update the changelog file located in a different place-->
...
```

## Parameters

### AssemblyInfoPath

Path to AssemblyInfo file. This is the only required parameter.

### ChangelogFilePath

Path where CHANGELOG.md file is located/created. Default is: .\CHANGELOG.md

### TagStart

Start git tag to get commit logs. If no one is provided, the last tag will be used. If the repo don't have any tag, the task will get all logs, since the first one, until HEAD.

### TagEnd

End git tag to get commit logs. Default value: HEAD.