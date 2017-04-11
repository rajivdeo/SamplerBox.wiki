Welcome to the forked SamplerBox wiki!

SamplerBox eliminates creation of sound files (.sf2 or .sf3) format for your custom samples. This is definitely an easy way to enable playing new sample content thru standard Midi interface.

Following things are required for creating any modern sound instrument patch based on custom sound samples -

1. Velocity layered samples i.e. sample1 playing at velocity 0 - p1, sample2 playing at velocity >p1 - p2 etc. upto 127
2. Facility to enable or disable "Velocity to Volume" conversion - in addition to point 1 above
3. Facility to enable or disable generating sounds for missing notes by mathematical interpolation
4. Facility to attach more samples to one note and play them randomly - This was attempted by this fork.
5. Facility to do custom pitch blend/correction thru definition file for each sample
6. Easy way to change selected instrument during live performance

In addition, ability to use lowest (C0)/highest octave (C6) which is normally inaudible or musically unused, for custom actions like program change, drum/base loop on-off, tap tempo, tempo off etc.

 