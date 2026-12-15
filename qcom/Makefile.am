kvh2xml_headers = kvh2xml.h

kvh2xml_includedir = $(includedir)
kvh2xml_include_HEADERS = $(kvh2xml_headers)

pkgconfigdir = $(libdir)/pkgconfig
pkgconfig_DATA = kvh2xml.pc
EXTRA_DIST = $(pkgconfig_DATA)

if MBB_PL
SUBDIRS = mbb/sdx_target
else
SUBDIRS = qli/qcm6490 qli/qcs615 qli/qcs8275 qli/qcs8300 qli/qcs9100 qli/qcs9075 qli/sm8750 qli/GLYMUR qli/Kaanapali qli/MAHUA qli/X1E80100 qli/nord qli/shikra_cqs qli/shikra_iqs qli/HAWI qli/MAILI qli/arduino_monza qli/talos_lyra
SUBDIRS += qli/qcs6490_rubikpi3
endif
