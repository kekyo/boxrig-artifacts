# boxrig - Under MIT. One core and one matching set of public headers.
# Use the original translation units directly, skipping the Arduino wrappers.
set(sources src/lovyangfx/boxrig.cpp extras/core/codec.c extras/core/encoding.c extras/core/io.c extras/core/parser.c extras/core/printable_vector.c extras/core/utf8.c)
if(CONFIG_BOXRIG_VT)
    list(APPEND sources extras/core/clock.c extras/core/dcs.c extras/core/disabled.c extras/core/history.c extras/core/input.c extras/core/interpreter.c extras/core/notification.c extras/core/regex.c extras/core/screen.c extras/core/terminal.c extras/core/text.c extras/core/unicode.c extras/utf8proc/utf8proc.c)
    if(CONFIG_BOXRIG_KITTY_GRAPHICS)
        list(APPEND sources extras/core/graphics.c extras/core/graphics_base64.c extras/core/graphics_base64_vector.c extras/core/graphics_protocol.c extras/libpng/png.c extras/libpng/pngerror.c extras/libpng/pngget.c extras/libpng/pngmem.c extras/libpng/pngpread.c extras/libpng/pngread.c extras/libpng/pngrio.c extras/libpng/pngrtran.c extras/libpng/pngrutil.c extras/libpng/pngset.c extras/libpng/pngtrans.c extras/libpng/pngwio.c extras/libpng/pngwrite.c extras/libpng/pngwtran.c extras/libpng/pngwutil.c extras/zlib/adler32.c extras/zlib/compress.c extras/zlib/crc32.c extras/zlib/deflate.c extras/zlib/infback.c extras/zlib/inffast.c extras/zlib/inflate.c extras/zlib/inftrees.c extras/zlib/trees.c extras/zlib/uncompr.c extras/zlib/zutil.c)
    endif()
else()
    list(APPEND sources extras/core/compact.c extras/core/compact_vector.c extras/core/log_controls.c)
endif()
idf_component_register(SRCS ${sources} INCLUDE_DIRS "src")
target_compile_definitions(${COMPONENT_LIB} PUBLIC
    BOXRIG_VT=$<BOOL:${CONFIG_BOXRIG_VT}>
    BOXRIG_KITTY_GRAPHICS=$<BOOL:${CONFIG_BOXRIG_KITTY_GRAPHICS}>
    BOXRIG_LGFX_SCROLLBACK=$<BOOL:${CONFIG_BOXRIG_LGFX_SCROLLBACK}>
    BOXRIG_LGFX_SELECTION=$<BOOL:${CONFIG_BOXRIG_LGFX_SELECTION}>
    PRIVATE UTF8PROC_STATIC PNG_STATIC)
