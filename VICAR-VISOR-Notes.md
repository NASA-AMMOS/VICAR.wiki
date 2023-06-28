Notes on VICAR/VISOR:

The following issues have been noted with the Mac version:

* xvd will not load IMG (ODL/PDS3) files, it crashes immediately.  Simple workaround is to convert to VICAR:
`$R2LIB/copy xxx.IMG xxx.VIC`
and then display that in xvd.

* The marstie program will not invoke tp, which is the GUI tie point editor.  We believe this is a Mac security thing that should go away when we start signing the executables.

* It appears that parallel-processing programs using OMP are not working in parallel mode.  They work, just on a single thread.  Unclear if this is generally true yet.
