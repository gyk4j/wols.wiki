# Q: Why Java?

A: In the beginning, there is already a Python implementation at 
[wasg-register.py](https://github.com/zerotypic/wasg-register) by *Zerotypic*, 
and another 
[unofficial Python GUI](https://customautosys.com/products/lifestyle%20&%20productivity%20apps/wireless@sgx%20linux%20unofficial%20gui%20interface)
by Custom Automated Systems(R).

So I was inspired after studying [the registration protocol and all the cryptographic details as documented in details by Zerotypic](https://zerotypic.medium.com/making-wireless-sgx-work-on-linux-92216c66fdb7),
that I felt inspired if I could write something that behaves identically to the
official IMDA client on Linux, using the BouncyCastle cryptographic library,
some Java Swing and OpenJDK Temurin, instead of the Oracle JRE, with dash of
Python-style syntax rewritten in Java to mimic the original Python codes in
wasg-register.py. On the surface, it looks a little like Python, but is Java 
underneath.

In the end WOLS is an hybrid that looks like the official IMDA app user 
interface based on .NET, with a Python core ported from the original 
`wasg-register.py`.

It's also a personal challenge to do Python to Java porting.

# Q: Why does WOLS look familiar compared to the official IMDA app?

A: For the GUI, I visually eyeballed the font size, colors etc. and try to
   recreate it in Java Swing as closely as I could. The official app is a closed
   source .NET application, and I have absolutely no access to any .NET codes. 
   No copyright infringement, I guess.

# Q: Why does WOLS codes look weird?

A: I tried to retain the Python-like codes in several places, making minor
   necessary syntax tweaks to get it to compile under Java, while adding in a 
   thin facade layer mimicking the Python libraries and APIs but with real Java 
   implementation underneath.
   
   So the backend core codes look like Python, and the GUI frontend visually 
   resembles the official app. :) Maybe someone would recreate a JavaFX/OpenJFX
   fork of it, or a Mono version back to .NET.
   
# Q: Why bother with preserving code similarity with `wasg-register.py`?
   
A: As `wasg-register.py` is still actively developed, with developers 
   contributing useful updates and changes, it is easier to locate the changes
   and incrementally add them to the Java-based `wols` if they somehow still 
   look similar.
   
# Q: Would it work with an older X version of Y distribution?

A: In theory, it should work if it has `nmcli` and if it can run Java 8.
   Whether it uses x.org or Wayland should not matter, since Java Swing has been
   stable and well-tested for years.
   
   Moreover, I have tested on Ubuntu and Fedora as examples for both `.deb` 
   and `.rpm` based distributions. No time to exhaustively test on more 
   distros.
   