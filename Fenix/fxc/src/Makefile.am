bin_PROGRAMS=fxc

INCLUDES= $(COMMON_CFLAGS) $(SDL_CFLAGS) -I../../include -I../inc 

fxc_LDADD= $(SDL_LIBS) -lz -ldl 

fxc_SOURCES=main.c main_div.c token.c identifier.c segment.c\
constants.c strings.c varspace.c procedure.c codeblock.c \
c_main.c c_data.c c_code.c c_debug.c dcbw.c \
messages.c error.c \
sysstub.c typedef.c ../../common/files.c ../../common/xctype.c

#noinst_HEADERS=../inc/codeblock.h ../inc/compiler.h ../inc/constants.h \
#../../include/dcb.h ../inc/errors.h ../inc/errors_st.h \
#../../include/files.h ../../include/files_st.h \
#../../include/fnx_loadlib.h ../inc/fxc.h ../inc/identifiers.h \
#../../include/offsets.h ../inc/procdef.h \
#../../include/pslang.h ../inc/segment.h \
#../../include/xstrings.h ../../include/sysprocs.h \
#../inc/token.h ../../include/typedef.h \
#../../include/typedef_st.h ../inc/varspace.h \
#../../include/xctype.h ../../include/xctype_st.h

#AM_CXXFLAGS = -I/usr/include/SDL -I../../include -I../inc

#INCLUDES=-I/usr/include/SDL -I../../include -I../inc -DTARGET_linux
