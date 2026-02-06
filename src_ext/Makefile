-include ../Makefile.config

CUDF    = cudf-v0.6.3
CUDFMD5 = 2032050868dac5e7fbc1d91673820160

EXTLIB    = extlib-1.5.3
EXTLIBMD5 = 3de5f4e0a95fda7b2f3819c4a655b17c

DOSE     = dose3-3.1.2
DOSEMD5  = 9cb193f693d5522a420f76f086421b73

CMDLINER    = cmdliner-0.9.3
CMDLINERMD5 = d63dd3b03966d65fc242246859c831c7

GRAPH    = ocamlgraph-1.8.1
GRAPHMD5 = 5aa256e9587a6d264d189418230af698

RE       = ocaml-re-1.2.0
REMD5    = 5cbfc137683ef2b0e91f931577f2e673

# Portable md5check
MD5CHECK = ocaml ../shell/md5check.ml

all: clone depends.ocp

depends.ocp: depends.ocp.boot
	cp $< $@

clone: cudf.stamp extlib.stamp ocaml-re.stamp ocamlgraph.stamp dose.stamp cmdliner.stamp


$(CUDF).tar.gz:
	$(FETCH) https://gitlab.com/irill/cudf/-/archive/$(word 2, $(subst -, , $(CUDF)))/$(CUDF).tar.gz
	$(MD5CHECK) $(CUDF).tar.gz $(CUDFMD5)

cudf.stamp: $(CUDF).tar.gz
	tar xfz $(CUDF).tar.gz
	rm -rf cudf
	mv $(CUDF) cudf
	@touch $@

extlib-git:
	@if [ -e extlib ]; then \
	  cd extlib; \
	  git pull; \
	else \
	  git clone --depth 1 https://github.com/ygrek/ocaml-extlib.git extlib; \
          cd extlib; \
	  hash=3fd315e16d457aae24da22049fb5db940bb2229a ; git fetch --depth 1 origin $$hash && git checkout $$hash ; \
	fi

$(EXTLIB).tar.gz:
	$(FETCH) http://ocaml-extlib.googlecode.com/files/$(EXTLIB).tar.gz
	$(MD5CHECK) $(EXTLIB).tar.gz $(EXTLIBMD5)

extlib.stamp: extlib-git
	mv extlib extlib0
	mv extlib0/extlib .
	rm -rf extlib0
	@touch $@

dose3-git:
	@if [ -e dose ]; then \
	  cd dose; \
	  git pull; \
	else \
	  git clone --depth 1 git://scm.gforge.inria.fr/dose/dose.git dose; \
	fi

$(DOSE).tar.gz:
	$(FETCH) https://gitlab.com/irill/dose3/-/archive/$(word 2, $(subst -, , $(DOSE)))/$(DOSE).tar.gz
	$(MD5CHECK) $(DOSE).tar.gz $(DOSEMD5)

dose.stamp: $(DOSE).tar.gz
	tar xfz $(DOSE).tar.gz
	cd $(DOSE) && patch -p1  < ../dose-pcre2re.diff && cd ..
	rm -rf dose
	mv $(DOSE) dose
	@touch $@

$(CMDLINER).tbz:
	$(FETCH) http://erratique.ch/software/cmdliner/releases/$(CMDLINER).tbz
	$(MD5CHECK) $(CMDLINER).tbz $(CMDLINERMD5)

cmdliner.stamp: $(CMDLINER).tbz
	tar xfj $(CMDLINER).tbz
	rm -rf cmdliner
	mv $(CMDLINER) cmdliner
	@touch $@

$(GRAPH).tar.gz:
	$(FETCH) https://github.com/backtracking/ocamlgraph/releases/download/v$(word 2, $(subst -, , $(GRAPH)))/$(GRAPH).tar.gz
	$(MD5CHECK) $(GRAPH).tar.gz $(GRAPHMD5)

ocamlgraph.stamp: $(GRAPH).tar.gz
	tar xfz $(GRAPH).tar.gz
	rm -rf ocamlgraph
	mv $(GRAPH) ocamlgraph
	@touch $@

ocaml-re-git:
	@if [ -e ocaml-re ]; then \
	  cd ocaml-re; \
	  git pull; \
	else \
	  git clone --depth 1 https://github.com/ocaml/ocaml-re.git; \
          cd ocaml-re; \
	  hash=962c999ed4d470eda37f37e2edb65eafef262164 ; git fetch --depth 1 origin $$hash && git checkout $$hash ; \
	fi

$(RE).tar.gz:
	$(FETCH) https://github.com/ocaml/ocaml-re/archive/$(RE).tar.gz
	$(MD5CHECK) $(RE).tar.gz $(REMD5)

ocaml-re.stamp: ocaml-re-git
	@touch $@

clean:
	rm -rf *~

distclean: clean
	rm -rf cudf extlib ocaml-re ocamlgraph dose cmdliner
	rm -f depends.ocp
	rm -f *.tar.gz *.tbz *.stamp
