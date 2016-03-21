## Small-Maths-Library wiki

### Background
I found that I was rewriting a lot of the same code when working on different graphics projects, for a while I was using some good open source libraries that did the job although I found it a pain to re-download, link, include those libs into my new projects. So I decided to write my own maths library that I can very easily include into projects and has all the things I normally use, rather then a big library that I only used a part of. I've found this useful and I thought that someone else might find it equally as useful, so here it is.

### Usage 
As it is a small collection of files it is easy to include into your project, rather then tens or even hundreds of files that some other library have. Yes this could of been all written into just header files or even one header file, but I decided not to. All of the classes and functions are part of the namespace 'math'. The quickest way to use everything (apart from AABB's) is to include the 'Quat.h' file, to use AABB's you need to include 'AABB.h'. 

### Examples
````
#include "Quat.h"
#include <iostream>

int main()
{
    // create some 3D vectors
    math::Vec3 a(10.0f, 10.0f, 10.0f);
    math::Vec3 b(10.0f, 10.0f, 10.0f);
    float result = math::dot(a, b); // dot product

    // output result to console
    std::cout << result << std::endl;

    return 0;
};
````

### Troubleshooting
* **Type Redefinition** (i.e. 'math::Vec2': 'class' type redefinition)

This is normally caused when you already have a namespace called math, either in your code or a library that you are using, that you are declaring the same class. To fix this change a namespace to something else.
