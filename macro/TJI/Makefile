F2PY = f2py

all: tji2010x.so tji2010x_verbose.so 

tji2010x.so:
	$(F2PY) -c -m tji2010x tji2010x.for

tji2010x_verbose.so:
	$(F2PY) -c -m tji2010x_verbose tji2010x_verbose.for

clean:	
	rm -f tji2010x.so tji2010x_verbose.so	
