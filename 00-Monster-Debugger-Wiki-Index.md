The Monster Debugger Wiki has been set up as a tour through the different sections of the applications. In this tour we'll cover including the Monster Debugger in your application and how to use it for debugging. The chapters of this tour are:

* [1. Introduction](https://github.com/demonsters/monsterdebugger/wiki/01.-Introduction)
* [2. Quick start](https://github.com/demonsters/monsterdebugger/wiki/02.-Quick-start)
* [3. Linking the client SWC (to your Flash project)
](https://github.com/demonsters/monsterdebugger/wiki/03.-Linking-the-client-SWC-(to-your-Flash-project))
* [4. Debugging an Adobe Flex application](https://github.com/demonsters/monsterdebugger/wiki/04.-Debugging-an-Adobe-Flex-application)
* [5. Debugging on a mobile device](https://github.com/demonsters/monsterdebugger/wiki/05.-Debugging-on-a-mobile-device)
* [6. The application panel](https://github.com/demonsters/monsterdebugger/wiki/06.-The-application-panel)
* [7. Highlight & inspect](https://github.com/demonsters/monsterdebugger/wiki/07.-Highlight-&-inspect)
* [8. The properties panel](https://github.com/demonsters/monsterdebugger/wiki/08.-The-properties-panel)
* [9. The methods panel](https://github.com/demonsters/monsterdebugger/wiki/09.-The-methods-panel)
* [10. The traces panel](https://github.com/demonsters/monsterdebugger/wiki/10.-The-traces-panel)
* [11. The memory monitor](https://github.com/demonsters/monsterdebugger/wiki/11.-The-memory-monitor-panel)
* [12. Breakpoints](https://github.com/demonsters/monsterdebugger/wiki/12.-Breakpoints)

If you still have questions left after following the tour, please take a look at our FAQ.

## Frequently Asked Questions
Although we did our monstrous best to give you as much information as we can about how to use the debugger, you might still have some questions. Most common questions are answered here, but if you still have one after reading this faq, going through the Wiki, reading the [ASDoc](http://monsterdebugger.com/asdoc/) and the help that is included in the Monster Debugger, you can reach us at: MonsterDebugger@deMonsters.com

__Q: What is the Monster Debugger?__

A: A lightweight open source debugger for Adobe Flash, Flex and AIR projects. Made and maintained by design studio De Monsters.

__Q: Why did you change the source path from 'nl' to 'com’?__

A: As you may know, De Monster are from The Netherlands and thus we originally used nl.demonsters.debugger as the classpath. But since our focus has shifted more and more to an international profile, we decided it was better to use com.demonsters.debugger instead. It also makes sense from a users point of view as most common libraries are placed in the com folder as well.

__Q: Why is the Monster Debugger open source?__

A: We believe that by sharing useful tools to the Flash, Flex, AIR community, we can do our part in making the world a better place for designers and developers. Cheesy but true.

__Q: Can I use the Monster Debugger with ActionScript1 or 2 projects?__

A: No, the client class of the Monster Debugger is written in ActionScript3. As far as we know nobody else has created a ActionScript2 version of the client class as of yet. If do, please let us know!

__Q: What does the Monster Debugger add to the already existing internal debugger in Flex Builder?__

A: The internal Flex Debugger is great, but there are some drawbacks that are not present with the Monster Debugger:

You can't use it if you develop your application or website with the Flash IDE

You can't use it on live sites without installing the Flash Debug Player
You can't customize the internal debugger to suit your needs.
You can't use it to debug installed live running AIR applications (only those that are started from the Flex builder IDE can be debugged using the internal debugger)
Of course there also some features in the internal Flex debugger that we don't support, like memory profiling. But you can use both debuggers during development if it suits your need.

__Q: How can I modify the Monster Debugger?__

A: Start by downloading the source files from Github: https://github.com/demonsters/monsterdebugger. You will need a copy of Flash Builder 4 or FDT 4 with the latest Adobe Flex SDK (version 4.5) to edit and compile the code.

__Q: How can I contribute my code to the Monster Debugger?__

A: Get in touch with us by emailing us at MonsterDebugger@deMonsters.com. We are always looking for developers or designers who can contribute.

__Q: I have a neat idea or found an annoying bug, how can I report this?__

A: Just click on the feedback tab on the left side of your screen and share your thoughts.

__Q: I have included the client class, but nothing shows up in the debugger window?__

A: Try to run your application directly from the Flash IDE or on a server (live or localhost).

__Q: My application stalls when I use the trace function, what should I do?__

A: The object you are tracing might be too large to parse. You could adjust the depth of the trace. Example: ```MonsterDebugger.trace(this, myLargeObject, 0x000000, false, #)```. Replace # by any number to change the level. Default trace level is 4. You can find more information about advanced traces on our Wiki.

__Q: Will there be a MonsterDebugger V4.0?__

A: We hope so! We are working with the Monster Debugger on a daily basis. We will continue to update this version if we encounter bugs or come up with new features.

__Q: What happened to the previous versions of the Monster Debugger?__

A: The previous version are still available in the downloads section but we recommend using the latest version due to improved performance, features and error handling issues.

__Q: Are you guys in any way affiliated with Adobe?__

A: No, we just use their products on a daily basis and try to make our own work a little bit easier.

__Q: Can I use the Monster Debugger on my Mac, PC or Unix computer?__

A: Yes! Although we have only tested the Monster Debugger on Mac OS X and Windows 7, since it is made with Adobe AIR it should work fine on Unix, Vista, etc.

__Q: What license did you choose for the Monster Debugger?__

A: Monster Debugger is released under the GNU General Public License.

__Q: Can I hire De Monsters?__

A: Sure, just contact us at MonsterDebugger@deMonsters.com or check out http://www.deMonsters.com.

__Q: Can I use Monster Debugger with framescripts?__

A: No, framescripts are for douchebags.