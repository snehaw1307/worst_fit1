WORST FIT MEMORY ALLOCATION

Project

Simulation of Contiguous Memory Allocation using the Worst Fit
technique.

Course: Operating Systems (1BCS304) Programming language: C Compiler
used in the report: GCC / MinGW Environment mentioned in the report:
Windows 11

FILES

worst_fit.c - Original C program transcribed from the supplied report.
README.txt - Instructions for compiling and running the program in VS
Code.

ABOUT THE PROGRAM

The program implements the Worst Fit memory allocation algorithm.

For each process, it: 1. Checks all currently available memory blocks.
2. Selects the largest block that can hold the process. 3. Allocates the
process to that block. 4. Subtracts the process size from the selected
block. 5. Reports whether each process was allocated. 6. Displays the
remaining free space in every block.

The C source has been transcribed from the program listing in the
supplied PDF. The program logic has not been intentionally changed.

REQUIREMENTS

-   Visual Studio Code
-   A C compiler such as GCC (MinGW-w64 on Windows)
-   The VS Code C/C++ extension is recommended for editing and
    IntelliSense.

OPEN THE PROJECT IN VS CODE

1.  Extract the project folder if you downloaded the ZIP file.
2.  Open Visual Studio Code.
3.  Select File > Open Folder.
4.  Select the folder named worst_fit_memory_allocation.
5.  Open worst_fit.c in the Explorer panel.

COMPILE AND RUN ON WINDOWS

1.  Open the VS Code terminal: Terminal > New Terminal.

2.  Make sure the terminal is in the folder containing worst_fit.c.

3.  Compile the program with:

    gcc worst_fit.c -o worst_fit.exe

4.  Run it with:

    ._fit.exe

If the command ‘gcc’ is not recognized, install/configure a GCC
toolchain such as MinGW-w64 and add its bin folder to the Windows PATH.
Reopen VS Code after updating PATH.

COMPILE AND RUN ON LINUX OR macOS

Open the VS Code terminal in the project folder and run:

gcc worst_fit.c -o worst_fit

Then run:

./worst_fit

SAMPLE INPUT

Enter number of memory blocks: 4 Enter sizes of memory blocks: 250 300
450 600 Enter number of processes: 4 Enter sizes of processes: 280 340
360 150

EXPECTED SAMPLE RESULT

Process Size Block Status P1 280 B4 Allocated P2 340 B3 Allocated P3
360 - Not Allocated P4 150 B4 Allocated

Remaining free space in each block: Block 1: 250 Block 2: 300 Block 3:
110 Block 4: 170

The program’s actual console formatting uses tab characters.

GITHUB

To publish the project: 1. Create a new repository on GitHub. 2. Open
the project folder in VS Code. 3. Open Terminal > New Terminal. 4. Run
the following commands (replace the URL with your own repository URL):

git init git add worst_fit.c README.txt git commit -m “Add Worst Fit
memory allocation program” git branch -M main git remote add origin
https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git git push -u origin
main

NOTES AND LIMITATIONS FROM THE REPORT

-   The program uses fixed-size arrays of 20 elements.
-   It assumes valid positive integer input.
-   It does not implement process deallocation, memory compaction, or
    merging of adjacent free areas.
-   The report describes one process per allocation request and
    independent memory blocks.

IMPORTANT

The source code is provided as shown in the report. No additional input
validation or algorithm changes have been added.
