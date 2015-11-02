+ ### Mech Code 
    Needs major refactoring, possibly repathing as /mob/ to handle damage and other code.

+ ### Mob Code 

    Needs major refactoring, mostly rewriting procs to be object-oriented. Expand carbon features to /mob/ base where desired (ie. Should simple_mobs have blood? Reagent-handling?)




+ ### Gas Mixtures Datums

+ ### Setup Preferences Preview Image
    Have the image draw it's equipment based on the equipment on the job datum that the image represents instead of just hardcoded icon paths.

+ ### Powernets
    var/area/A = src.loc.loc is not a valid way to find an area, looking at you /obj/machinery/proc/powered(var/chan = -1)!

+ ### Gamemode and Roundstart code

+ ### Emotes

+ ### NTSL, Telecomms and the signal datum.

+ ### Atmos Machinery

+ ### Spells

+ ### Camera Code
A BUNCH of things don't work in pictures, and/or are horrifically broken. Camera Code uses the (largely) expensive over-the-top getFlatIcon() proc.
My suggestion is for them to use the appearence objects, now that we have read access to those, it should make things like Maptext and Matrix rotations all work in pictures without hacks.

+ ### Machines and Object UI
Machines/Objects have ```set_machine()``` and ```unset_machine()```, mobs have a ```machine``` var pointing to the machine they're currently using, those machines use that to update and refresh their UIs (in ```updateDialog()``` and ```updateUsrDialog()```), the issue is that this system is ancient, and unmaintained, lots of ```Topic()``` and UI stuff relies on ```unset_machine()``` being called when the UI is closed, this isn't always the case, and leads to people opening UIs for other people who have previously used the machine and are next to it.


