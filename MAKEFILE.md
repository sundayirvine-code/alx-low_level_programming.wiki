### Build Systems  
Build systems are tools that automate the process of building software, which involves compiling source code into executable programs or libraries. They typically work by reading a set of rules and dependencies defined in a configuration file and using these to determine how to build the software.  
There are many different build systems available, each with its own strengths and weaknesses. Here are some of the most popular ones:   
 
- `Make`: Make is a build tool that uses a Makefile to define rules 
  and dependencies for building software. It is widely used for 
  building C and C++ programs, but can also be used for other 
  programming languages.
- `CMake`: CMake is a cross-platform build tool that generates 
  Makefiles or other build system files based on a CMakeLists.txt 
  configuration file. It is commonly used for building C and C++ 
  programs, but can also be used for other programming languages.
- `Gradle`: Gradle is a build tool that is widely used for building 
  Java projects. It uses a Groovy-based DSL to define build 
  configurations, and can also be used for building Android 
  applications.
- `Maven`: Maven is another popular build tool for Java projects. It 
  uses an XML-based configuration file called a pom.xml file to 
  define build configurations, and can also manage project 
  dependencies.
- `Ant`: Ant is an older build tool for Java projects that uses an 
  XML-based configuration file to define build configurations. It is 
  still used in some legacy Java projects.
- `Bazel`: Bazel is a build tool that is designed for large, complex 
  software projects. It uses a configuration file called a BUILD 
  file to define build rules and dependencies, and supports a wide 
  range of programming languages.
- `Ninja`: Ninja is a fast, lightweight build system that is 
  designed for high-performance builds. It uses a simple 
  configuration file to define build rules and dependencies, and can 
  be used for building C, C++, and other programming languages.  

A Makefile is a file used by the make utility to build executable programs and libraries from source code files. It contains rules that define how to build each target, dependencies between targets, and commands to execute to build each target.  
Makefiles are used to help decide which parts of a large program need to be recompiled.   
Make can also be used beyond compilation too, when you need a series of instructions to run depending on what files have changed.  
Interpreted languages like Python, Ruby, and Javascript don't require an analogue to Makefiles. When files in interpreted languages change, nothing needs to get recompiled. When the program runs, the most recent version of the file is used.    
Note: Makefiles must be indented using TABs and not spaces or make will fail.  

### Makefile Syntax  
A Makefile consists of a set of rules. A rule generally looks like this: 

```c
targets: prerequisites
	command
	command
	command
```  

- The targets are file names, separated by spaces. Typically, there 
  is only one per rule.
- The commands are a series of steps typically used to make the 
  target(s). These need to start with a tab character, not spaces.
- The prerequisites are also file names, separated by spaces. These 
  files need to exist before the commands for the target are run. 
  These are also called `dependencies`.  

Example:  

```c
hello:
	echo "Hello, World"
	echo "This line will always print, because the file hello does not exist.
```  

- We have one target called hello
- This target has two commands
- This target has no prerequisites  

We'll then run `make hello`. As long as the `hello` file does not exist, the commands will run. If `hello` does exist, no commands will run.  

Example 2:  
create a file called `blah.c`  

```c
int main()
{
    return 0;
}
```  

Create a makefile that compiles a single C file.  

```c
blah:
    cc blah.c -o blah
```  

run `make`. Since there's no target supplied as an argument to the make command, the first target is run. In this case, there's only one target (blah). The first time you run this, blah will be created. The second time, you'll see make: 'blah' is up to date. That's because the blah file already exists.   
But there's a problem: if we modify `blah.c` and then run make, nothing gets recompiled.   
We solve this by adding a prerequisite:  

```c
blah: blah.c
	cc blah.c -o blah
```   
Make decides if it should run the `blah` target. It will only run if blah doesn't exist, or `blah.c` is newer than blah.  
What it's attempting to do is decide if the prerequisites of blah have changed since blah was last compiled. That is, if blah.c is modified, running make should recompile the file. And conversely, if blah.c has not changed, then it should not be recompiled.  
To make this happen, it uses the filesystem timestamps as a proxy to determine if something has changed. This is a reasonable heuristic, because file timestamps typically will only change if the files are modified. But it's important to realize that this isn't always the case. You could, for example, modify a file, and then change the modified timestamp of that file to something old. If you did, Make would incorrectly guess that the file hadn't changed and thus could be ignored.  

Example 3:  

```c
blah: blah.o
	cc blah.o -o blah # Runs third

blah.o: blah.c
	cc -c blah.c -o blah.o # Runs second

# Typically blah.c would already exist, but I want to limit any additional required files
blah.c:
	echo "int main() { return 0; }" > blah.c # Runs first
```   

The above Makefile ultimately runs all three targets.  
When you run make in the terminal, it will build a program called blah in a series of steps: 
- Make selects the target blah, because the first target is the 
  default target
- blah requires blah.o, so make searches for the blah.o target
- blah.o requires blah.c, so make searches for the blah.c target
- blah.c has no dependencies, so the echo command is run
- The cc -c command is then run, because all of the blah.o 
  dependencies are finished
- The top cc command is run, because all the blah dependencies are 
  finished
- That's it: blah is a compiled c program  

If you delete blah.c, all three targets will be rerun.  
If you edit blah.c (and thus change the timestamp to newer than blah.o), the first two targets will run.  
If you run touch blah.o (and thus change the timestamp to newer than blah), then only the first target will run.  
If you change nothing, none of the targets will run.   

### Make clean  
clean is often used as a target that removes the output of other targets, but it is not a special word in Make.  
Example:  

```c 
some_file: 
	touch some_file

clean:
	rm -f some_file
```  

clean is a target that is not first (the default), and not a prerequisite. That means it'll never run unless you explicitly call make clean  
It's not intended to be a filename. If you happen to have a file named clean, this target won't run, which is not what we want   

### Variables   
Variables can only be strings. You'll typically want to use `:=`, but `=` also works.  

```c
files := file1 file2
some_file: $(files)
	echo "Look at this variable: " $(files)
	touch some_file

file1:
	touch file1
file2:
	touch file2

clean:
	rm -f file1 file2 some_file
```    

### Targets  
#### The all target  
Making multiple targets and you want all of them to run? Make an all target. Since this is the first rule listed, it will run by default if make is called without specifying a target.  

```c
all: one two three

one:
	touch one
two:
	touch two
three:
	touch three

clean:
	rm -f one two three
```  

#### Multiple targets   

```c
all: f1.o f2.o

f1.o f2.o:
	echo $@
# Equivalent to:
# f1.o:
#	 echo f1.o
# f2.o:
#	 echo f2.o
```    

### Automatic Variables and Wildcards  
#### `*` Wildcard  
Both `*` and `%` are called wildcards in Make, but they mean entirely different things. `*` searches your filesystem for matching filenames. Always wrap it in the `wildcard` function.  

```
thing_wrong := *.o # Don't do this! '*' will not get expanded
thing_right := $(wildcard *.o)

all: one two three four

# Fails, because $(thing_wrong) is the string "*.o"
one: $(thing_wrong)

# Stays as *.o if there are no files that match this pattern :(
two: *.o 

# Works as you would expect! In this case, it does nothing.
three: $(thing_right)

# Same as rule three
four: $(wildcard *.o)
```  

#### `%` Wildcard  



### Installing Make  
- `sudo apt update`: update our operating system  
- `make -version`: Check if make is already installed or not.
- `sudo apt install make`: install the make package
- `ls /usr/bin/make`: check the make directory on our system in 
  order to use the make package.









