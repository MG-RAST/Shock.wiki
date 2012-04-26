1.  The first test of shock is a simple round trip on the local host to the
base resource.

> this is a block quote

foreach iter ( 1 2 3 4 5 6 7 8 9 10 )
  time perl -e 'for($i=0; $i<1000; $i++){`curl -s -N http://localhost:8000`;}'
end
