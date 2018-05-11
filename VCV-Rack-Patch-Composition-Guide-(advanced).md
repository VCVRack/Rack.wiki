It is understood that the vast majority of users (Rackheads) will be building and managing patches within the VCV Rack environment. Given that patches are saved as JSON, it's possible to look behind the curtain at the guts of a patch. This guide is to help those wishing to "tweak" (at their own risk of course) their patches. "Why", one might ask?

Here are a few of examples -- the first two are "just looking" and the third is more advanced as it would actually change certain patches (you'd have to write the corresponding modification script/code yourself, of course):

1. How many times I use the VCV Console in the 20 or so patches I've created?
1. Have I used Vult's free modules enough to justify the upgrade to the paid-modules?
1. I just got a new audio interface and I'd like to "fix" all my patches to use that instead of my default OS audio output

### Guidelines

1. when exporting/importing Core Audio Interface modules, make sure the exported audio device is unspecified (e.g. `deviceName=""` to ensure it doesn't collide with an existing Audio Interface module already in the current patch
1. if you're having stability issues/crashes after changing a patch manually, delete `autosave.vcv`, troubleshoot/fix your patch changes, and try again
