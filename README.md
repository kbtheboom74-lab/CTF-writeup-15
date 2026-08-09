# CTF-writeup-15



CTF Writeup: Static ain't always noise
Got handed a compiled binary called static plus a helper shell script (ltdis.sh), and the challenge's title is basically hinting up front that there's real, meaningful signal buried in what looks at a glance like meaningless binary junk.

How I Approached It
Rather than just running the binary blind and hoping something useful happened, I used the helper script that came with it. Looking at ltdis.sh, it runs two things back to back: objdump to fully disassemble the binary into raw assembly instructions, and strings to pull out any human-readable text sitting inside the file. Running it produced two separate output files — one full of disassembly (static.ltdis.x86_64.txt) and one full of extracted printable text (static.strings.txt).

What Was Actually Going On
Compiled binaries carry a lot more human-readable information than people expect at first — leftover variable names, debug symbols, hardcoded strings, error messages, and sometimes, like here, a flag left sitting in the file as plain, unencrypted text. None of that gets hidden or obfuscated automatically just because the file as a whole is a binary executable; you just need the right tool to pull the readable parts back out. In this case there was no need to actually trace through the disassembly or understand any of the program's logic — the flag itself was just sitting in the data section as a plain string.

How I Solved It
I opened up static.strings.txt, the file full of extracted text, and grepped it for picoCTF — grep picoCTF static.strings.txt — which pulled the flag straight out on its own line. Never had to open or make sense of the disassembly file at all; the strings output alone was enough.

What I Took Away From It
Before diving deep into reversing a binary's actual logic with a disassembler or debugger, always check the easy stuff first. Running strings on an unknown binary takes about two seconds, and surprisingly often — like here — the flag, a hardcoded password, or at least a big hint is just sitting there in plain text, no reverse engineering required at all.
