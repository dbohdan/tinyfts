TCLSH ?= tclsh

test: tinyfts
	$(TCLSH) tests/tests.tcl

tinyfts: GNUmakefile tools/titlecat tools/wrap tinyfts-dev.tcl style.css.tcl vendor/wapp/wapp.tcl
	printf '#! /usr/bin/env tclsh\n# tinyfts single-file bundle.\n' > $@
	$(TCLSH) tools/titlecat style.css.tcl vendor/wapp/wapp.tcl tinyfts-dev.tcl >> $@
	chmod +x $@

style.css.tcl: style.css GNUmakefile tools/wrap
	$(TCLSH) tools/wrap $< :: 'dict set state css' > $@

clean:
	-rm tinyfts style.css.tcl

.PHONY: clean test
