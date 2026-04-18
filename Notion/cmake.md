  

# key concepts

## target

target is [link](https://hsf-training.github.io/hsf-training-cmake-webpage/04-targets/index.html) for example add_executable(<target> ….) or add_library(<target> …) the target could be referenced after

## subdirectory

add subdirectory need subdirectory have CmakeLists.txt

the subdirectory/CmakeLists.txt should define a target.

# trick keep in mind

## clear cache after change cmake variable.

cache is a bitch. using ctrl+shift+p → cmake:delete cache and reconfigrate to refresh cache.