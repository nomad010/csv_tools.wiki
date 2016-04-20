Welcome to the csv_tools wiki!

Ideas: 

0) Proper testing, csv_cat will simplify this a bit. Rectangular CSVs, when split and recombined should be identical to the original modulo a final newline.

1) It might only make sense to keep the input buffer on the stack as you always read from it sequentially, while the output buffers are also written to sequentially, however in bits and pieces.

2) Record the 'average' length of a field to make better use of rawmemchr vs just looping and getting the next column there. 'wc' does this, it keeps track of 'line lengths' to avoid the function call overhead of memchr. wc seems to use a limit of 15 chars before memchr becomes efficient, but since we are using rawmemchr I would need to test and profile. This would be a big win for empty columns as I am sure rawmemchr is pretty wasteful for them.

3) More efficient testing and creation of new columns. Maybe a good idea is to have a pre-warmed list of columns that. Column creation happens so rarely on the usual rectangular case that turning code inside out to avoid this might be a win.

4) We are constrained by IO in this program. Even in the best case where the input is in the OS cache we still only save roughly 50% of the time as we still have to write things out and still process the input structure. T copy from the readme:


The performance of the program can be decomposed as follows:

T<sub>total</sub> = T<sub>input</sub> + T<sub>output</sub> + T<sub>CPU</sub> where T is time.

Which is:

T<sub>total</sub> = S<sub>input</sub>/V<sub>input</sub> + S<sub>output</sub>/V<sub>output</sub> + T<sub>CPU</sub> where S is size and V is speed.

* For rectangular CSVs we write roughly the same amount as read: T<sub>total</sub> = S/V<sub>input</sub> + S/V<sub>output</sub> + T<sub>CPU</sub>

These figures can be collected by running the command under GNU time(usually /usr/bin/time) with the -v option.
I believe T<sub>wall</sub> corresponds to T<sub>total</sub>, and T<sub>user</sub> + T<sub>system</sub>	corresponds to T<sub>CPU</sub>.

Any computational improvements can only really affect T<sub>CPU</sub>. To give a rough estimated, on my machine a 200MB csv was split in ~5s, however the timings varied in the 5s range. My hard drive seems to capable of 100MB/s reads and ~80MB/s writes. This gives about:
5s = 200MB/100MB/s + 200MB/80MB/s + T<sub>CPU</sub>
which means T<sub>CPU</sub> is about 0.5s for the the app. The actual figure reported by time is approximately 0.8 seconds for the user(0.52s) and system(0.28s). Looks, like T<sub>CPU</sub> might just be T<sub>user</sub>. Regardless, any speedup to the code can only improve total execution by at most a small percentage. This percentage might differ by input size, however at 200MB. the best speedup is achieved by making T<sub>CPU</sub> go to 0, thus reducing overall runtime by 0.5s (Or about 5s/4.5s = 11%). If one instead alters the equation for runtime to: T<sub>total</sub> = S/V<sub>input</sub> + S/V<sub>output</sub> + S*I/V<sub>CPU</sub> where I is how inefficient the program is, measured in cycles/byte. We can see several interesting properties:

* On my 2.5GHz machine, for the test case above we get: 0.5s = 200MB*I/2500MHz giving us I = 6.25Mcycles/MB or about 6.25 cycles per byte. Obviously, this is a back of the envelope calculation so the reality could be very different.

* Modern CPUs are very complicated so the equation might not reflect reality on a superscalar out of order execution machine.

* Any improvements to the program can only really affect I. Decreasing it to 5 cycles per byte would yield approximately 0.1 of a second improvement. Decreasing it to one would yield approximately 0.42 seconds improvement.

* I is significantly closer to what the program is doing and could probably be worked out by looking at the code  on a case by case basis.

I feel that an optimistic upper bound for this problem should be roughly 2 cycles per byte on average. This is roughly 3x faster than the system currently performs