project('libchdr', 'c',
        version: '0.3.0',
        default_options: ['default_library=static'])

libchdr_inc = include_directories('include')

libchdr_priv_inc = include_directories('src', 'deps/lzma-26.02/include')

libchdr_sources = files(
  'deps/lzma-26.02/src/LzmaDec.c',
  'src/libchdr_bitstream.c',
  'src/libchdr_cdrom.c',
  'src/libchdr_chd.c',
  'src/libchdr_codec_avhuff.c',
  'src/libchdr_codec_cdfl.c',
  'src/libchdr_codec_cdlz.c',
  'src/libchdr_codec_cdzl.c',
  'src/libchdr_codec_cdzs.c',
  'src/libchdr_codec_flac.c',
  'src/libchdr_codec_huff.c',
  'src/libchdr_codec_lzma.c',
  'src/libchdr_codec_zlib.c',
  'src/libchdr_codec_zstd.c',
  'src/libchdr_flac.c',
  'src/libchdr_huffman.c',
)

libchdr_args = [
  '-DCHDR_SYSTEM_ZLIB',
  '-DWANT_RAW_DATA_SECTOR=1',
  '-DWANT_SUBCODE=1',
  '-DVERIFY_BLOCK_CRC=1',
  '-DLOWRAM_TARGET=0',
]

# QEMU already links zlib, and libzstd when available; use those rather than
# libchdr's bundled miniz/zstd so the final link never carries two copies of
# the same symbols. The bundled zstd decoder is only a fallback.
libchdr_deps = [dependency('zlib')]
zstd_dep = dependency('libzstd', required: false)
if zstd_dep.found()
  libchdr_deps += zstd_dep
  libchdr_args += '-DCHDR_SYSTEM_ZSTD'
else
  libchdr_sources += files('deps/zstd-1.6.0/zstddeclib.c')
endif

libchdr_lib = static_library(
  'chdr',
  libchdr_sources,
  include_directories: [libchdr_inc, libchdr_priv_inc],
  c_args: libchdr_args,
  dependencies: libchdr_deps,
  override_options: ['warning_level=0', 'werror=false'],
)

libchdr_dep = declare_dependency(
  include_directories: libchdr_inc,
  link_with: libchdr_lib,
  dependencies: libchdr_deps,
)

meson.override_dependency('libchdr', libchdr_dep)
