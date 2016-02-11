I am trying to build on i.MX6 Sabre-lite and have the following error:

In file included from code/sdl/../renderer/tr_local.h:31:0,
                 from code/sdl/sdl_input.c:33:
code/sdl/../renderer/qgl.h:30:26: fatal error: SDL_opengles.h: No such file or directory
 #include <SDL_opengles.h> 


This file is on my system at "/usr/local/include/SDL2/SDL_opengles.h" (AFAIK SDL_opengles.h only exists in SDL2).





