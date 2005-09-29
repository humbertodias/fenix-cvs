bin_PROGRAMS = fxi

INCLUDES = $(COMMON_CFLAGS) $(SDL_CFLAGS) -I../../include -I../inc 

fxi_LDADD = $(SDL_LIBS) -lz -ldl -lpng -lSDL_mixer -lvorbisfile -lvorbis 

fxi_SOURCES = main.c dcbr.c instance.c strings.c \
        i_main.c i_debug.c i_func.c \
	    g_main.c g_maps.c g_blit.c g_texts.c g_pal.c g_draw.c \
		g_systexts.c g_console.c g_scroll.c g_flic.c g_mode7.c \
		img_png.c img_pcx.c sound.c pathfind.c fnc_exports.c \
		g_conversion.c g_font.c g_fpg.c g_blendop.c f_bgload.c \
		f_cd.c f_sort.c fbm.c fgc.c fpl.c f_joystick.c i_copy.c  \
		../../common/dirs.c ../../common/regex.c \
		../../common/files.c ../../common/xctype.c g_profiler.c i_saveload.c mmx_scale2x.c mmx_main.c

#hacer un if con mmx para activarlo o no 
noinst_HEADERS=../inc/fxi.h    ../../include/files.h ../../include/xctype.h \
          ../../include/offsets.h ../../include/pslang.h ../inc/fmath.h

#AM_CXXFLAGS = -I/usr/include/SDL -I../../include -I../inc

#-lm
#INCLUDES=-I/usr/include/SDL -I../../include -I../inc -DTARGET_linux
