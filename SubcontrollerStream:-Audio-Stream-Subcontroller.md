> Due to the way that Godot handles inputs, the default way for handling sound results in sound being on repeat.  So if you have a sound that is intended to only play once, extra work is required.

What this subcontroller lets you do is feed it a set of parameters for a sound stream and then it creates a new sound stream to your specifications.  If given parameters that specify only a single play, it will automatically stop the sound and delete the stream once it is finished playing.

### Known Issues

Currently, I've had minor issues with the single play functionality.  Since its implementation is dependent on a timer that runs off the game's clock that is technically independent of the time that elapses in the audio stream playthrough, it's possible for the game performance to throw the timer clock off sync, resulting in a single sound play stream not being stopped when intended.  I've had instances of it working fine and others of it being off.  Not entirely sure how to get around this just yet.