_Last updated 12/19/2017 by @ElvenMonky_

# Support of [Interfaces](https://developer.amazon.com/docs/custom-skills/request-types-reference.html#service-interface-reference-json).
As of [this commit](https://github.com/AreYouFreeBusy/AlexaSkillsKit.NET/commit/ece6b09968cf50e49de9cd9c734ab4e4cbdd16fe) source code provides quite consistent implementation with following notes:

* Does not provide specific object models for different render templates.

Next step can be to publish new version of NuGet package with these changes (presumably 1.6).

# .Net Core support
There is a quite good [port](https://github.com/tonysurma/AlexaSkillsKit.NET/tree/dotnetcore) by @tonysurma. With few issues:

* In [SpeechletRequestSignatureVerifier.cs](https://github.com/tonysurma/AlexaSkillsKit.NET/blob/dotnetcore/AlexaSkillsKit.Lib/Authentication/SpeechletRequestSignatureVerifier.cs) in line 200 should be `if (_certCacheAbsoluteExpiration **<** DateTimeOffset.UtcNow)`
* ".vscode" folders should not be under version control.

The problem for original library is quite deeper.

First point is related to AlexaSkillsKit.Net library development environment. Current solution supports VS 2012 IDE. [.Net Standard](https://docs.microsoft.com/en-us/dotnet/standard/net-standard) requires at least ".NET Core 1.x SDK" to target .Net Framework, which in turn requires at least VS 2015 (preferably VS 2017 or VS Code) as a development environment.
Problem can be solved by having separate project and solution files for 2 versions.

Form NuGet perspective we need to provide multi-target NuGet package to allow VS 2012 users to continue to use the library. It looks like [.Net Standard NuGet packages support will never be added to VS 2012](https://github.com/NuGet/Home/issues/3131) And unfortunately, new way to [declare NuGet packages in .csproj file](https://docs.microsoft.com/en-us/nuget/guides/create-net-standard-packages-vs2017) does not seem to support multi-targeting and only creates .Net Standard NuGet packages. So, we probably stick to the .nuspec as described [here](https://docs.microsoft.com/en-us/nuget/create-packages/supporting-multiple-target-frameworks). This also enforces destination files project structure, when preparing NuGet package for publishing.

Alternative approach would be to have separate branch and possibly separate NuGet feed for .Net Standard library version. This however complicates sharing of feature development.

Estimated version to support this feature is 2.0. However, there are few more thing to consider to be included in 2.0 release as described in "Extensibility" section below.

# Extensibility

One problem with current library implemntation and structure is that it is quite difficult to extend with new requests and interfaces being invented by Amazon. Hot fix for existing interfaces was to inject all new features directly into the core library. However in a long run this is not a best way to go. First let count possible drawbacks of current solution:

* Particular Speechlet might deal only with specific subset of existing interfaces. Some may need only standard requests.
* If new request type arrives Speechlet author have to wait for new library version to be released or fork from source code and reference it directly to make necessary changes.
* No generic certificate, signature and time stamp validation methods are exposed making Skill authors to convert incoming data from their HTTP API formats to System.Net.Http's specific HttpRequestMessage. One good example is "ASP.NET Core Web API"'s HttpContext.

The better solution would be to make core library extensible for new requests, interfaces and .Net REST API libraries and extract all interface or implementation specific code to separate NuGet packages. This will allow 3rd-party authors ability to add their own implementations for new frameworks and interfaces, possibly followed by including those implementations into main NuGet feed.

Here is the brief list of steps to make library extensible:
* Remove request parsing and validation code duplication
* Extract reusable parsing and validation interface (based only on built-in parameter types)
* Refactor `SpeechletRequestEnvelop.FromJson` to allow registering deserializers for specific request types instead of hardcoded `switch`-based request type resolution.
* Allow interfaces to register their own state within [Context object](https://developer.amazon.com/docs/custom-skills/request-and-response-json-reference.html#context-object) (better then AudioPlayer state is currently handled)
* Allow interfaces to register their own deserialization code for [System.Device.Supported Interfaces object](https://developer.amazon.com/docs/custom-skills/request-and-response-json-reference.html#system-object)
* Allow interfaces to register their own handlers for specific request types. Refactor `Speechlet.DoProcessRequest` accordingly.
* Extract existing interfaces into separate project libraries. Provide simplified interface registeration code for library consumers.
* Implement as separate provider libraries support for most common .Net Web Frameworks, primarily Asp.Net Core 1.x/2.x Web API.

The work on this is already started in following [fork](https://github.com/ElvenMonky/AlexaSkillsKit.NET/tree/extensibility) by @ElvenMonky. Any participation is greatly appreciated.

# Usability

There are few attempts to ease Speechlet response building process especially for complex responses that include one or more Directives. Just couple of references to notice:
* [Default responses](https://github.com/realares/Ra.AlexaSkillsKit.NET#3-default-responses) by @realares
* [Speechlet response builder](https://github.com/ElvenMonky/AlexaSkillsKit.NET/blob/speechlet-response-builder/AlexaSkillsKit.Lib/Speechlet/SpeechletResponseBuilder.cs) by @ElvenMonky

# Test coverage

Actively growing feature set requires better code coverage by at least Unit Tests. We need to find a resources and spend some time to shape our test plan and create tests for core library functionality.

# Documentation

Existing documentation requires significant update to reflect newly added features and nearest plans if possible.