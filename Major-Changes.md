##Changes to MODEL LOADING

Remember how hard it was to add models in NFM2? A lot of guessing, and lots of "Oh shit, Tornado Shark just turned into a road piece". 

Well, let's look at some code, shall we?

    String as[] = {
            "2000tornados", "formula7", "canyenaro", "lescrab", "nimi", "maxrevenge", "leadoxide", "koolkat", "drifter", "policecops", 
            "mustang", "king", "audir8", "masheen", "radicalone", "drmonster", "road", "froad", "twister2", "twister1", 
            "turn", "offroad", "bumproad", "offturn", "nroad", "nturn", "roblend", "noblend", "rnblend", "roadend", 
            "offroadend", "hpground", "ramp30", "cramp35", "dramp15", "dhilo15", "slide10", "takeoff", "sramp22", "offbump", 
            "offramp", "sofframp", "halfpipe", "spikes", "rail", "thewall", "checkpoint", "fixpoint", "offcheckpoint", "sideoff", 
            "bsideoff", "uprise", "riseroad", "sroad", "soffroad"
        };

Well, there's all the models...but where is, for instance, a dirt road piece? You have to look for it, or, try to remember the model ID (it's position in the as[] array). A bit of a bother either way. Let's keep going.

    URL url = new URL(getCodeBase(), "data/models.radq");
            ...
            for(; zipentry != null; zipentry = zipinputstream.getNextEntry())
            {
                ...
                do
                    if(zipentry.getName().startsWith(as[j]))
                        i = j;
                while(++j < 55);
                ...
                aconto[i] = new ContO(abyte0, medium, trackers);
                ...
            }

I guess it's straightforward, right? Oh, just remember to increment that '55' there, else things will fuck up.