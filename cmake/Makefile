ifdef STAGINGDIR
-include $(STAGINGDIR)/components.config
endif

CMAKE_EXTRA_ARGS += -DSTAGINGDIR="$(STAGINGDIR)"
CMAKE_PROJECTDIR = $(CURDIR)/..
CMAKE_EXTRA_ARGS += -DCOVERAGE="$(COVERAGE)"

all: cmake_all

clean: cmake_clean

doc: 
	CMAKE_EXTRA_ARGS+="-DGEN_DOC=y -DCMAKE_INSTALL_PREFIX=$(STAGINGDIR)" $(MAKE) all

test:
	$(MAKE) -C $(CMAKE_BUILDDIR)/test test/fast

.PHONY: all clean doc test

ifdef STAGINGDIR
include $(STAGINGDIR)/buildutils/auto.mk
include $(STAGINGDIR)/buildutils/cmake.mk
endif
