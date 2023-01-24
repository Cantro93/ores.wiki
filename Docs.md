
# Docs
## Loading library and creating required objects
In order to use [ores](https://github.com/Cantro93/ores/wiki/Reference#ore), you need to load the library, create the ore and then, create one or more [smelters](https://github.com/Cantro93/ores/wiki/Reference#smelter) - support objects.
```cpp
//all required libraries will load automatically
#include "ore.h"
//create ore
ore<int> example_ore({1, 2, 3, 4, 5});
//define "pusher" - function for placing new elements in the container, used by smelters
void PushToVector(vector<int>& container, int data)
{
  container.push_back(data);
}
//create smelter - object which will allow for communication between ore and container, e. g. vector.
ore<int>::smelter<vector<int>> example_smelter(example_ore, PushToVector);
```
> ** INFORMATION: the function sending items to the container must have syntax like this: **
```cpp
void name_here(container& cont_name, type el_name)
{
...
}
```
where `container` is container type (e. g. `vector<int>`),
and `type` is a type of data sent to the container.
## Using ores
Ores were created to help with drawing items from defined pool, and this paragraph is about how to use this ability.
#### 1. Informing smelter about the number of elements to be drawn
```cpp
example_smelter(32);
```
This will tell the [smelter](https://github.com/Cantro93/ores/wiki/Reference#smelter) to draw 32 items when called.
If you want to tell the [smelter](https://github.com/Cantro93/ores/wiki/Reference#smelter) that this number must be used temporarily, use this syntax:
```cpp
example_smelter(32, true);
```
It will do one operation of drawing 32 items, and then default value will reset to 1.
#### 2. Running ore with targeting items to the container
To call drawing items with targeting them to the container, you have to use this code:
```cpp
vector<int> vec;
...
example_smelter >> vec;
```
#### 3. Combining operations
As the call smelter(quantity) returns a reference to the [smelter](https://github.com/Cantro93/ores/wiki/Reference#smelter), this can be used to simplify the operation code and make it more readable:
```cpp
vector<int> vec;
...
example_smelter(32) >> vec;
```
It also works with temporary variant:
```cpp
vector<int> vec;
...
example_smelter(32, true) >> vec;
```
## Randomizer Modification
The library comes with a default randomization algorithm, however, it may happen that the programmer wants to use a different algorithm for randomization. This paragraph explains how to do this.

First, you need a [randomizer](https://github.com/Cantro93/ores/wiki/Reference#randomizer) - in most cases it will probably be the function looking like this:
```cpp
type randomize(vector<type> pool)
{
  return pool[random_number(...)];
}
```
`random_number` is any number drawing algorithm, you can replace this content even with a specific mathematic operation.
`type` is a type of data.

If you will make any randomizer, you have to pass it to the ore, and then you will be able to use it through smelters:
```cpp
example_ore.set_randomizer(randomize);
```
