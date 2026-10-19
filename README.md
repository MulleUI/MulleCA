# MulleCA

#### Part of [MulleUI](https://github.com/MulleUI) — UIKit-shaped modular GUI libraries for mulle-objc.

MulleCA is used to stuff values into properties over a desired timespan.

You animate a property by setting up a `CABasicAnimation` for it and adding it
to a `CAAnimator`, which you then step with a clock each frame. The [example
below](#example) shows a complete animation of an `NSInteger` property named
`someIntegerValue`.



| Release Version                                       | Release Notes  | AI Documentation
|-------------------------------------------------------|----------------|---------------
| ![Mulle kybernetiK tag](https://img.shields.io/github/tag/MulleUI/MulleCA.svg) [![Build Status](https://github.com/MulleUI/MulleCA/workflows/CI/badge.svg)](//github.com/MulleUI/MulleCA/actions) | [RELEASENOTES](RELEASENOTES.md) | [DeepWiki for MulleCA](https://deepwiki.com/MulleUI/MulleCA)




## Documentation & Guides

* [API Summary](asset/dox/api/toc)
* [Coder Guide](asset/howto/coder/mulle-ca)
* [Debugger Guide](asset/howto/debugger/mulle-ca)
* [Verifier Guide](asset/howto/verifier/mulle-ca)

## Example

This animates an `NSInteger` property `someIntegerValue` from 0 to 1000 over
one second:

``` objc
#import <MulleCA/MulleCA.h>


@interface Foo : NSObject

@property NSInteger   someIntegerValue;

@end


@implementation Foo

- (void) setSomeIntegerValue:(NSInteger) value
{
   printf( "%td\n", value);
   _someIntegerValue = value;
}

@end


int   main( void)
{
   CAAnimator                       *animator;
   CABasicAnimation                 *animation;
   Foo                              *foo;
   double                           timestamp;
   struct _mulle_objc_property      *property;

   // create object, get property, create an animation for this property

   foo      = [Foo object];
   property = MulleObjCInstanceSearchProperty( foo, @selector( someIntegerValue));

   animation = [[[CABasicAnimation alloc] initWithProperty:property
                                         startIntegerValue:0
                                           endIntegerValue:1000
                                                   options:NULL] autorelease];
   [animation setAnimationObject:foo];

   /*
    * animator now runs animation with our fake timestamps
    */
   animator = [CAAnimator object];
   [animator addAnimation:animation];

   for( timestamp = 0.0; timestamp <= 1.2; timestamp += 0.2)
      [animator animateWithAbsoluteTime:timestamp
                          animationRate:1.0 / 60.0];
   return( 0);
}
```

In a real display loop you call `animateWithAbsoluteTime:animationRate:`
before drawing, passing the current time and the expected frame rate
(`1.0/60.0` for 60Hz). The `animationRate` is used for quantizing the
animation, which ensures an accurate final value is stored in the property;
passing `0.0` keeps the values continuous.

## Build the demo

The `demo/` folder is a [mulle-sde](//github.com/mulle-sde) project:

``` sh
cd demo
mulle-sde craft
```


### You are here

![Overview](overview.dot.svg)





## Add





### Add MulleCA as a cmake subproject

In your code include its header:

``` c
#include <MulleCA/MulleCA.h>
```

Add MulleCA and its dependencies to your `CMakeLists.txt` with
[FetchContent](https://cmake.org/cmake/help/latest/module/FetchContent.html):

``` cmake
include( FetchContent)

include_directories( SYSTEM "${CMAKE_BINARY_DIR}/include")

set( MULLEUIBASE_TAG "master" CACHE STRING "branch or tag to fetch MulleUIBase from")

FetchContent_Declare( MULLEUIBASE
   GIT_REPOSITORY https://github.com/MulleUI/MulleUIBase.git
   GIT_TAG        "${MULLEUIBASE_TAG}")
FetchContent_MakeAvailable( MULLEUIBASE)

set( MULLE__OBJC__TOOLS_TAG "master" CACHE STRING "branch or tag to fetch mulle-objc-tools from")

FetchContent_Declare( MULLE__OBJC__TOOLS
   GIT_REPOSITORY https://github.com/mulle-objc/mulle-objc-tools.git
   GIT_TAG        "${MULLE__OBJC__TOOLS_TAG}")
FetchContent_MakeAvailable( MULLE__OBJC__TOOLS)

set( MULLECA_TAG "master" CACHE STRING "branch or tag to fetch MulleCA from")

FetchContent_Declare( MULLECA
   GIT_REPOSITORY https://github.com/MulleUI/MulleCA.git
   GIT_TAG        "${MULLECA_TAG}")
FetchContent_MakeAvailable( MULLECA)

target_link_libraries( ${PROJECT_NAME} PUBLIC MulleCA)
```

Or add to your mulle-sde project with:

``` sh
mulle-sde add github:MulleUI/MulleCA
```

## Install

Use [mulle-sde](//github.com/mulle-sde) to build and install MulleCA and all dependencies:

``` sh
mulle-sde install --prefix /usr/local \
   https://github.com/MulleUI/MulleCA/archive/latest.tar.gz
```

### Manual Installation

Install the requirements:

| Requirements                                 | Description
|----------------------------------------------|-----------------------
| [MulleUIBase](https://github.com/MulleUI/MulleUIBase)             | Part of [MulleUI](https://github.com/MulleUI) — UIKit-shaped modular GUI libraries for mulle-objc.
| [mulle-objc-tools](https://github.com/mulle-objc/mulle-objc-tools)             | 📒 Lists mulle-objc runtime information contained in executables.

Download the latest [tar](https://github.com/MulleUI/MulleCA/archive/refs/tags/latest.tar.gz) or [zip](https://github.com/MulleUI/MulleCA/archive/refs/tags/latest.zip) archive and unpack it.

Install **MulleCA** into `/usr/local` with [cmake](https://cmake.org):

``` sh
PREFIX_DIR="/usr/local"
cmake -B build                               \
      -DMULLE_SDK_PATH="${PREFIX_DIR}"       \
      -DCMAKE_INSTALL_PREFIX="${PREFIX_DIR}" \
      -DCMAKE_PREFIX_PATH="${PREFIX_DIR}"    \
      -DCMAKE_BUILD_TYPE=Release &&
cmake --build build --config Release &&
cmake --install build --config Release
```


## Author

[Nat!](https://mulle-kybernetik.com/weblog) for Mulle kybernetiK  



