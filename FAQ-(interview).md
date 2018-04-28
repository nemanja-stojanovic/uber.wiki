# 1. Standardna arhitektura računara:

– Aritmetičke jedinice (arithmetic/logic unit)
– Upravljačke jedinice (control unit)
– Memorijske jedinice (memory unit)
– Ulazno-izlazne jedinice (input/output unit)

**References: **
[link1](https://pcarhitektura.wordpress.com/fon-nojmanova-arhitektura/ )
[link2](https://www.slideshare.net/YongHeuiCho/basic-computer-architecture-52614569)

# 2. Tipovi memorija u upotrebi pri radu sa racunarima:

Sistemske(unutrasnje memorije): 
RAM, ROM, KEŠ, BAFERI, Virtuelna i kontrolni set čipova.
U spoljne memorije spadaju memorije sa magnetnim pisanjem (hard disk) i sa optičkim pisanjem (flash disk, compact disc, disketa)

**References:**
[link](https://www.slideshare.net/JecaNemica/05-vrstememorija)

# 3. Opisati ciklus izvršavanja instrukcija u procesoru

То је процес путем којег рачунар преузима инструкције програма из своје меморије, одређује које радње инструкција захтева, и извршава те радње.
The time period during which one instruction is fetched from memory and executed when a computer is given an instruction in machine language. There are typically four stages of an instruction cycle that the CPU carries out:
Fetch the instruction from memory. This step brings the instruction into the instruction register, a circuit that holds the instruction so that it can be decoded and executed.
Decode the instruction.
Read the effective address from memory if the instruction has an indirect address.
Execute the instruction. Steps 1 and 2 are called the fetch cycle and are the same for each instruction. Steps 3 and 4 are called the execute cycle and will change with each instruction.

**References:**
[Link1](https://en.wikipedia.org/wiki/Instruction_cycle)
[Link2](https://olgicarakic.wordpress.com/2012/12/04/direktni-pristup-memoriji-dma/)

# 4.Šta se dešava kada se na kućištu računara pritisne "power" dugme?

Dotok struje u maticnu plocu. Pokrece se BIOS. Racunar pokrece automatsko testiranje (POST). Operativni sistem se ucitava u RAM memoriji. Program za ocitavanje operativnog sistema se ucitava iz hard diska u RAM.Nakon ovoga, racunar je spreman za interakciju sa korisnikom.
Power Supply Delivers Power to the Motherboard. The System BIOS is run from the CMOS Chip that is located on the Motherboard near a battery that is used to charge the chip. The PC performs a power-on self-test (POST). The Operating System is loaded into RAM. The boot loader is loaded from the Hard drive into main memory, RAM.When the boot loader finishes its task, it turns control of the PC over to the operating system. Then, the OS is ready for user interaction.

**References:**
[Link1](https://prezi.com/aobccwndmz2m/what-happens-when-you-press-the-power-button/)

# 5. Šta se dešava kada se pritisne tipka na tastaturi?

Tastatura salje odredjeni kod tastera mikrokontroleru. Mikrokontroler ga predaje baferu.Kontroler salje signal procesoru. Procesor prosledjuje informaciju operativnom sistemu da je pritisnut taster. OS proverava u kom prozoru je pritisnut taster (u slucaju da je Windows) i salje infrmaciju tom prozoru. Prozor dalje odlucuje kako se postupa sa datom informacijom u zavisnosti od tipa tastera.
The keyboard sends a scan code of the key to the keyboard controller (Scan code for key pressed and key released is different). The keyboard controller interprets the scan code and stores it in a buffer. The keyboard controller sends a hardware interrupt to the processor. Assuming you are using a multitasking operating system like Windows, the operating system software decides which window you pressed the key in and sends a message to that window telling it a key was pressed.The window decides what to do with the keypress.

**References:**
[Link1](http://www.pcguide.com/intro/works/exampl-c.html)
[Link2](https://www.hackerearth.com/practice/notes/write-a-step-by-step-execution-of-things-that-happen-after-a-user-presses-a-key-on-the-keyboard-use-as-much-detail-as-possible/)

# 6. Šta je to `virtuelna memorija`?

Virtuelna memorija je tehnika upravljanja memorijom koja se implementira koristeći i hardver i softver. Ona mapira memorijske adrese koje koristi program, nazivaju se virtuelne adrese, u fizičke adrese u memoriji računara. Procesi ili taskovi glavnu memoriju vide kako neprekidni adresni prostor ili kako kolekciju neprekidnih segmenata. Operativni sistem upravlja virtuelnim adresnim prostorima i dodeljuje stvarnu memoriju virtuelnoj memoriji. 
Virtual memory (also virtual storage) is a memory management technique that provides an "idealized abstraction of the storage resources that are actually available on a given machine which "creates the illusion to users of a very large (main) memory."

**References:**
[Link1](http://www.znanje.org/abc/tutorials/operatingsystems/01/24_virtuelna_memorija.htm)
[Link2](https://computer.howstuffworks.com/virtual-memory.htm)
[Link3](https://en.wikipedia.org/wiki/Virtual_memory)

# 7. Opisati razliku izmedju **process**-a i **thread**-a.

Program je niz instrukcija koji ostvaruje neki algoritam. Proces je program u statusu izvršavanja, zajedno sa svim resursima koji su potrebni za rad programa. Proces je instanca programa koji se izvrsava u memoriji racunara. Thread (nit) je deo procesa i vise niti u okviru jednog procesa dele istu memoriju, dok vise procesa radi uvek u odvojenim memorijskim prostorima.
Thread and Process are two closely related terms in multi-threading. The main difference between the two terms is that the threads are a part of a process, i.e. a process may contain one or more threads, but a thread cannot contain a process. In programming, there are two basic units of execution: processes and threads. They both execute a series of instructions.

**References:**
[Link1](https://web.math.pmf.unizg.hr/nastava/rp2/pred8/pred8.html)
[Link2](http://www.differencebetween.info/difference-between-process-and-thread)
[Link3](https://stackoverflow.com/questions/200469/what-is-the-difference-between-a-process-and-a-thread)

# 8. Koja je razlika između **multiprocessing**-a i **multithreading**-a?

Više niti u okviru jednog procesa dele istu memoriju, dok više procesa radi uvek u odvojenim memorijskim prostorima.
The key difference between multiprocessing and multithreading is that multiprocessing allows a system to have more than two CPUs added to the system whereas multithreading lets a process generate multiple threads to increase the computing speed of a system.Multiprocessing system executes multiple processes simultaneously whereas, the multithreading system let execute multiple threads of a process simultaneously.Creating a process can consume time and even exhaust the system resources. However creating threads is economical as threads belonging to the same process share the belongings of that process.Multiprocessing can be classified into symmetric multiprocessing and asymmetric multiprocessing whereas, multithreading is not classified further.

**References:**
[Link1](https://techdifferences.com/difference-between-multiprocessing-and-multithreading.html)
[Link2](https://medium.com/@nbosco/multithreading-vs-multiprocessing-in-python-c7dc88b50b5b)
