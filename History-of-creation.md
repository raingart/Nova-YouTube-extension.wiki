### Prelude
As always, it all started from a stimulus. I used two extensions, and at some point they began to conflict with each other. I found the reason it turned out to be commonplace. But in the process of searching, I found that they both load their code monolithically. In one of the extensions, I used only two points, everything else was unnecessary to me. But at the same time, due to the architecture, these capabilities were loaded and caused a conflict.
Then I looked at what else I use several userScripts, and each of them includes its own Jquery library or even Vue.js. I was amazed at the ratio of garbage to actually needed code. This is how this extension came about.

### Choice of architecture
I immediately gave up using other libraries. These are unnecessary abstractions for the pitiful functionality that was needed.
I also remembered an article where Node.js was discussed. Where projects using it have almost a singularity of dependencies. A real rabbit hole.
Quickly running through the extensions installed in my search for those based on the modular structure, there was only one [hoverzoom](https://github.com/extesy/hoverzoom/). He was a template. Even now, there is a slight similarity in the file structure.

### Design
After choosing the structure, it was necessary to choose a design. I liked [YouTube +](https://github.com/ParticleCore/Particle). And the mini-map idea was taken from [ImprovedTube](https://github.com/code4charity/YouTube-Extension). The idea for tabs was taken from Chomium (when it stood out for its trapezoidal tabs)

### Forerunners
At first I wanted to compile the code with the extensions I already use. But as it turned out, most of them are minified without open src. Around that moment, one of the two extensions that conflicted YouTube + later renamed to [Iridium](https://github.com/ParticleCore/Iridium) whose author announced that he was starting to rewrite. Because he was fed up with the constant change in the design of YouTube (then he switched to Polymer) and most of the scripts have already completely broken due to the change in API. And there weren't many ready-made extensions.
By the way, YouTube+ was the successor of [YouTube Center](https://openuserjs.org/scripts/YePpHa/YouTube_Center), which also died in due time when YouTube was switching from flash to HTML5. Btw the YouTube Center had an heir [maia-yt](https://github.com/YePpHa/maia-yt) was stillborn.
And perhaps the only API that did not break was the choice of video quality - surprisingly, but probably it was simply found faster how to change it. And I just bumped into it. 

The result was that I started writing the extension when there was a scorched field. All old scripts were broken. New ones are either minified, or their functionality is incredibly scarce.

It turns out that the two main predecessors of my then future expansion were
- [YouTube Center](https://github.com/YePpHa/YouTubeCenter/) - who died due to the fact that all his logic was based on close communication with the API. And when it changed, the extension could be completely thrown into the trash.
- [YouTube +](https://openuserjs.org/scripts/ParticleCore/YouTube_+) / [Iridium](https://greasyfork.org/en/scripts/37902-iridium) - fell for a similar reason. Then YouTube was actively redesigning and introducing the loading of html-blocks in parts. Which required constantly updating the extension.

In order not to repeat the mistakes of my predecessors, I initially chose the path of binding most events to [HTML5 Event](https://developer.mozilla.org/en-US/docs/Web/Events). To get as far as possible from using the YouTube API. Unfortunately, I only partially succeeded.
Web Events turned out to be not omnipotent, and probably half of all the possibilities had to be implemented by observing elements on a constant DOM. That is, in the design of YouTube pages. In essence, repeating then the path of the rewritten Iridium. I even thought to quit writing another extension. But the author of Iridium was so slow to add new features (a couple of months). That this allowed me not to abandon this project. Although even then I wanted it.
I wrote an extension, and tried to implement everything so that whoever gets it in the future could restore most of the functions by changing the selectors. Also, the structure in the form of plugins will allow you to disable those parts that will stop working in the future. In general, I did everything to make the extension crash-resistant. And plugins are standalone. If someone wants to cut them out for their userScript. I'm not sure if it worked. But I did everything I could.

When the extension more or less took shape, I started looking for an opportunity to port it to UserScript. Since after the "second browser war" only one and a half browsers survived, this is Chromium and Firefox. And Firefox treated its users so disgustingly. Constantly redesigning and ditching old extensions in favor of Google's crx. That is, in fact, there is only one browser left.
In such a monopoly, porting to userScript has proven to be a matter of the extension's survival.

### Webstore
Now the UserScript version has turned into a beta version of the extension.
Publishing to Chrome Webstore got complicated:
- Moderation takes a day or more.
- Two-factor verification is required for publication.
- Next year there will be a mandatory transition to manifest v3.

All of this becomes a barrier. Instead of timely updates with fixes, I waste time on bureaucracy.
As a result, UserScript becomes the main version. You can even call it a beta version. And the extension becomes legacy.

### greasyfork vs openuserjs
Why is there no version in greasyfork.org. I had a problem with him from the very beginning. I wrote to support several times, no one answered me. You cannot tweak the extension without necessarily changing the version.
Compared to openuserjs.org, the moderation is much stricter. Also a more active community. Anarchy thrives on openuserjs with a lot of freedom. But greasyfork despite the seeming severity. Under this shell it turns out that malicious or useless scripts do not block even after a complaint. The only barrier is only at the time of publication. openuserjs is much less popular. Due to lack of moderation must suck out viruses. It turns out that this is not the case. And the overall quality of the scripts is the same as in greasyfork. Only publishing and maintaining is easier.

**Upd(early 2022)** openuserjs has gone crap. The period of anarchy ended, they began to introduce new types of protection. In the beginning, there were mandatory requirements to indicate the update link and the license. Now captcha with restrictions on entry from different devices. Fuck became. (Here) [https://github.com/OpenUserJS/OpenUserJS.org/issues/1928] link to the developers answer. At the same time, the site continues to crash with an error of 500. If they don't stop acting up, I'll delete all scripts and send them to fuck.