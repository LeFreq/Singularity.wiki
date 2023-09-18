Audio Processing Unit.

Preliminary input spec:
* list of individual frequencies.  Duration is all expected to be equal.  Send a different list for changing lists.
* Output to speaker: yes or no (if no, will store waveform to memory address?)
* and(x, y, z) point in space for stereo, spatial positioning of the audio sound.

Preliminary outp
* volume (hardware should be built onto the box, as audio plays a critical role in the OS)
*

This is a subprocessor to take (potentially lists) of frequency, duration data.  If a list is given, wave forms are calculated and summed in the APU for generation to the speaker.

Alternatively, it can take a stream of time-domain intensity data to implement any recording.

Also, shoul dhave the ability to do 3d stereo-spatial mapping to  complement the [[CYBERSPACE]] visuals.  A person's particular location in this space is set (more or less) once, and they live there, until they 1) change their node name, 2) becomes a high-reputation object creator and they start gravitating towards the center of their octant.