# Ruach Studio's branch of muscriptor.cpp

This branch is [Ruach Studio](https://github.com/igrbible/Ruach_Studio)'s derivative of [DamRsn/muscriptor.cpp](https://github.com/DamRsn/muscriptor.cpp). We hide nothing and are not ashamed of it: what we take from upstream and what we change in it are both here in the open.

## What the Studio uses

The Studio's sound-to-MIDI step (HERESY 1834) builds muscriptor.cpp from source with CMake FetchContent at upstream commit `c8adc019677ed3479fa3c22c1a117d662382f347`, unchanged. The tag `ruach-pin` marks that commit. Our own small program over it, `ruach_muscriptor.cpp` (the sound in, a type-1 MIDI file and the notes as JSON out) and its CMake, live in the Studio's tree, not here.

## What this branch changes

One commit over the pin: **a CUDA build, experimental and not in the Studio build yet** (an open item of HERESY 1834). It adds a `MUSCRIPTOR_CUDA` option (off by default) to `cpp/CMakeLists.txt` that turns on ggml's CUDA backend, and lists the NVIDIA cards through `ggml-cuda` in `cpp/src/device.cpp`, ahead of Vulkan so the same cards are not listed twice. Enumerating the cards opens a CUDA context on each, so the Studio means to ask only after it has picked a free card. It is not yet proven on the cards. If it proves itself, it is a candidate for a pull request upstream.

## Licences

Upstream's code keeps its MIT licence and notice. Our changes are under the GNU Affero General Public License, version 3 or later, as Ruach Studio's release states for its patches over the code it builds on. The MuScriptor weights (Mirelo and Kyutai) are CC BY-NC 4.0 and are not in this repository.
