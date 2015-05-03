# Less configuration changes and sources
I had trouble with the Less config, it appears things have become a little shakey in the sbt 2.11 build.  

First and Foremost dynamic recomp fails quite frequently. It's also a pain to get set up to begin with.

From the [guide](https://www.playframework.com/documentation/2.1.0/JavaGuide1) I found that the previous way of less recomp was sbt recompiling any *.less file sitting in /assets/.

Now it appears that this is not the case. Sbt-Less' readme states that only main.less will be recomped. I think this is due to the issues caused by dodgey recompiles in past iterations. The [Sbt-Less readme](https://github.com/sbt/sbt-less) gives a basic idea of how to setup the less configuration of a project.

## Add the Less patterns to the build.sbt file
For the plugin to pick up a less file and drop its compiled CSS into the /public/ folder it has to be included in a filter pattern in the build.sbt file:  

`includeFilter in (Assets, LessKeys.less) := "main.less" | "login.less"`  
`excludeFilter in (Assets, LessKeys.less) := "_*.less"`  
`LessKeys.compress in Assets := true`  
[See this in the repo](https://github.com/jmacmi2/zentasks/blob/9061824fd9e8df71931911a1afdac0e119a4a79a/build.sbt)  
_Note: LessKeys.compress enables minification, this isn't required but it is useful_

## Clean, Update, Compile, Assets, Run
I don't know which of the activator commands above really kicked things back into action, but when things weren't working I ran the following activator commands from the project root directory:  
1. **clean** - Cleans compiled scala files (might clean the target directory as well, haven't worked that out yet)  
2. **update** - Updates dependencies (rather than relying on the step in run  
3. **compile** - Recompiles sources into target  
4. **assets** - Need to confirm this but It's supposed to compile the assets dir sources  
5. **run** - Finally run and retry loading localhost:9k, at this point things were working again  