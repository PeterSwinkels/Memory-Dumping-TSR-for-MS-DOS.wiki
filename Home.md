Notes:
1. This project is meant to be assembled using the Netwide Assembler (NASM).
2. After having executed the TSR the F12 key can be used to dump all conventional memory (1 mb) to the MemDump.dat file.
3. Near the start of the file is the following line: "REDIRECTED_TO EQU 0xFF    ; Defines the redirected interrupt's new vector.". This value can be redefined if another interrupt vector is desired.
4. Available interrupt vectors can be listed using the program at: https://github.com/PeterSwinkels/List-Available-Interrupts