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

    ContO aconto[] = new ContO[55];

Don't forget about incrementing that one either.

So, what? If I wrote this well enough, I've convinced you that the current model loading system is spotty at best. What have I done to fix it? Well, here's the loadbase() in UNFM2..

    private void loadbase(final ContO conto[], Medium medium, Trackers trackers, xtGraphics xtgraphics) {			
		xtgraphics.dnload += 6;
		try {
			ZipInputStream zipinputstream;
			final File file = new File(new StringBuilder().append("").append("data/models.radq").toString());
			zipinputstream = new ZipInputStream(new FileInputStream(file));
			ZipEntry zipentry = zipinputstream.getNextEntry();
			for (; zipentry != null; zipentry = zipinputstream.getNextEntry()) {
				int models_count = 0;
				final int car_count = car_models.length;
				final int track_count = track_models.length;
				//final int extra_count = extra_models.length;

				for (int car = 0; car < car_models.length; car++)
					if (zipentry.getName().startsWith(car_models[car]))
						models_count = car;

				for (int track = 0; track < track_models.length; track++)
					if (zipentry.getName().startsWith(track_models[track]))
						models_count = track + car_count;

				for (int extra = 0; extra < extra_models.length; extra++)
					if (zipentry.getName().startsWith(extra_models[extra]))
						models_count = extra + track_count + car_count;

				int entire_size = (int) zipentry.getSize();
				final byte[] model_data = new byte[entire_size];

				int unknown_1 = 0;
				int unknown_2;
				for (; entire_size > 0; entire_size -= unknown_2) {
					unknown_2 = zipinputstream.read(model_data, unknown_1, entire_size);
					unknown_1 += unknown_2;
				}
				System.out.println("contos: " + models_count + " / name: " + zipentry.getName());
				conto[models_count] = new ContO(model_data, medium, trackers);

				xtgraphics.dnload++;
			}
			System.out.println((car_models.length+track_models.length+extra_models.length)); ///be sure to add your added arrays here
			zipinputstream.close();
		} catch (Exception exception) {
			System.out.println("Error Reading Models: " + exception);
		}
		System.gc();
	}

If you look closely, and know what you're looking for, you'll see the inner for loops are quite easy to understand. Most of what's going on is clear and straightforward. That's _almost always_ a good thing in programming.
You might have noticed there's no String array, that's because they have been moved to outside the method. They come in handy later on.

    final String car_models[] = { "2000tornados", "formula7", "canyenaro", "lescrab", "nimi", "maxrevenge", "leadoxide",
			"koolkat", "drifter", "policecops", "mustang", "king", "audir8", "masheen", "radicalone", "drmonster" };

	final String track_models[] = { "road", "froad", "twister2", "twister1", "turn", "offroad", "bumproad", "offturn",
			"nroad", "nturn", "roblend", "noblend", "rnblend", "roadend", "offroadend", "hpground", "ramp30",
			"cramp35", "dramp15", "dhilo15", "slide10", "takeoff", "sramp22", "offbump", "offramp", "sofframp",
			"halfpipe", "spikes", "rail", "thewall", "checkpoint", "fixpoint", "offcheckpoint", "sideoff",
			"bsideoff", "uprise", "riseroad", "sroad", "soffroad" };

	final String extra_models[] = {  };

Wow, a separate array just for extra models. Genius! And the greatest thing is you don't need to increment _any_ arrays, all that is done automatically.

    ContO aconto[] = new ContO[car_models.length + track_models.length + extra_models.length]; // be sure all your arrays get in here

All you have to do is
- Add a model into the extra_models array
- Profit

And if that isn't enough, because this new system give you the ability to jostle around models and for the most part, not get burned, I added in a new method called getModel() that returns a model ID (or position in the ContO array) from a model NAME. Everything prints on startup as well, so you can easily see if your model is working.

    contos: 0 / name: 2000tornados.rad
    ...
    contos: 54 / name: soffroad.rad
    55

Note that the output above was from 

    System.out.println("contos: " + models_count + " / name: " + zipentry.getName());

inside the new loadbase, not getModel(). getModel() outputs like this:

    found model 0 matching string "2000tornados"