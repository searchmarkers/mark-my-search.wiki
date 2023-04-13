# Mark My Search Plugins

MMS Plugins are separate browser extensions which, when installed, communicate with Mark My Search to extend ("plug into") its functionality. They can provide their own user interfaces to existing features, provide save-and-restore functionality, or even add completely new features that interact with the main extension in exciting new ways.

This page is intended to be a community resource that, hopefully, will inspire others to make their own plugins!

See ideas and existing plugins on the [Plugin Roadmap](https://github.com/orgs/searchmarkers/projects/1)

🚧 __Note that no plugin API currently exists, nor have any plugins been attempted. I plan to begin work on this in mid 2023.__ 🚧 

## Documentation

### User Interfaces

WIP

## MMS Flavours

Unfortunately, web compatibility is hard, website extensions especially so. Some websites are impossible to highlight, and will never be supported by Mark My Search since it would require __website specific code__, which as a strictly __general use extension__ cannot be allowed. This is where MMS Flavours come in!

An _MMS Flavour_ is a separately released edition of Mark My Search that packages its own highlighter code in full. This differentiates it from other types of plugin, which reuse the primary code of the already-installed main extension.

Highlighter code may be modified for increased performance or efficiency on a particular set of websites, without compromising the more general use experience.

### Startup

- Register the extension ID with Mark My Search
- Register a _handled URL filter_ that will match all URLs handled by the Flavour, linking to its extension ID

### Execution

__Condition__: Invocation by Mark My Search when a _handled URL_ is assigned keywords. MMS will continue to track the keywords as normal.

- Execute the highlighter listening to events from the main extension.
- Direct all messages to the main extension. Flavours should be able to function without their own background script.