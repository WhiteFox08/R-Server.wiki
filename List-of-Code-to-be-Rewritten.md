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