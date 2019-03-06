Welcome to the firefly_api wiki!

Here we present the _amazingly simple_ API for loading your own data into a Firefly instance. If you can open your data as numpy arrays you can visualize it within the browser using Firefly! 

It's as simple as 
```
reader = Reader()
particle_group = ParticleGroup()
reader.addParticleGroup(particle_group)
reader.dumpToJSON()
```

Make sure to clone a copy of [Firefly](www.github.com/ageller/Firefly) and then you're off to races!