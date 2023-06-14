The goal here is to setup a writable development image with a brainvisa distribution.
This could useful for testing new packages (apt, pip3, ...) installation.

# 1. Enable user namespace mapping
sudo sysctl -w kernel.unprivileged_userns_clone=1

# 2. Add user
sudo singularity config fakeroot --add <user>

# 3. Create writable image from file
singularity build --fakeroot --sandbox casa-dev-5.0-8-writableimage casa-dev-5.0-8.sif

# 4. Install brainvisa distribution
mkdir brainvisa-master-dev-5.0-8-writable
singularity run --no-home --bind brainvisa-master-dev-5.0-8-writable:/casa/setup:rw casa-dev-5.0-8-writableimage/ distro=brainvisa

# 5. Run root session in image to be able to test install of new packages in system
singularity run --no-home --fakeroot --writable casa-dev-5.0-8-writableimage /bin/bash

Now you are able to modify the system and test new packages install in the image
you can also use the readonly system using:
casa-dev-5.0-8-writableimage/bin/bv bash

# 6. Create .sif file from writable image
singularity build casa-dev-5.0-8.sif casa-dev-5.0-8-writableimage/