# AI Chat App

This is an AI Chat Application that should do the following:

- consume OpenAI SDK
- provide chat interface
- allow tool execution
- implement native AI chat experience

The starting point is a multi-platform project created with `Xcode` 26.2.
Each different AI tool workflow lives in different branch.
The experiment is ongoing process, because the workflows are improving. 
Also they depend on the models which are part of the flow.

Check the final [results](#results) here.

## The Experiment

The repo illustrates current AI development state applied and documented at 2026-03-01 (March'26).
The task is to build a working app, that uses external service, with AI tools and to compare the results and the tools used. 

#### Final Report: 

The final results should be presented on the main project page (part of `README.md`). Screenshots, video and any other illustrations showing the experience would be a great addition to the repo.

## External libraries

To implement such a project, it's best to do a proper research of the open-source libraries, which will fit. By integrating those, the app development time will be reduced massively.

> Don't forget that the research of such libraries (that can be used) is as well `development`.

### Swift Library Candidates

[SwiftUI Chat Library](https://github.com/exyte/Chat) - very popular chat framework. Quick look at Google will be enough to identify it.

[SwiftChat Library](https://github.com/EnesKaraosman/SwiftyChat) - another good looking chat library. Quick win when using Google.

The following libraries are listed [here](https://developers.openai.com/api/docs/libraries/#swift).
[AI API Library](https://github.com/lzell/AIProxySwift)
[OpenAI Kit Library](https://github.com/dylanshine/openai-kit)
[OpenAI Library](https://github.com/MacPaw/OpenAI/)

## How to install a library?

To do that without any problems - the library should provide a way to be installed using SwiftPackageManager `spm` for short.

## Results

TBD

Based on the results above, you can consider using AI tools to speed up your development skills. 