# User Manual

This user manual is meant for anyone wishing to use the *Levels Debugger Ruby* within the Atom text editor. The goal is to get you started quickly and to introduce you to the features offered by the debugger. No prior knowledge about Atom or debugging in general are required, though programming experience will be helpful to write code that can be debugged.

To follow this guide, you will need the following:

* A computer running either Windows 7 or later, Ubuntu 16.04 LTS or later or macOS 10.10 or later.
* Access to the internet and a web browser to download software.

The *Levels Debugger Ruby* was designed to be used with the *levels framework* and the programming language Ruby. This requires the [`levels`](https://github.com/lakrme/atom-levels) and [`levels-language-ruby`](https://github.com/lakrme/atom-levels-language-ruby) Atom packages (more on that later) as well as a current Ruby installation. If you do not have Ruby installed on your computer, please install it before continuing with this guide. The latest version of Ruby can be downloaded [here](https://www.ruby-lang.org/en/downloads).

## Installing Atom and a Java Runtime Environment

To get started, you'll first need to install the Atom text editor. It's free and doesn't require you to register to download. Visit [this](https://atom.io) website and select the installer or compressed archive file (e.g. `.zip`) for your platform (Windows, Ubuntu or macOS). Once downloaded, run the installer or decompress the archive file. If you choose the installer, a wizard will help you install the software. If you're unsure about what to select during the installation, keep the default settings which work well for our purposes. The wizard will install Atom and inform you upon completion at which point you'll have Atom installed on your computer.

Next, you will need a Java Runtime Environment (JRE) to run the debugger. You may already have one installed on your computer. If you do, make sure it supports at least Java 8. If you're unsure whether Java 8 is supported by the JRE currently installed on your computer, consider installing the most recent version. We're going to use Oracle's JRE for our purposes, however, any Java SE compliant JRE will work.

To download the Oracle JRE, visit [this](https://www.oracle.com/technetwork/java/javase/downloads/index.html) website. Choose the JRE that is right for your platform (Windows, Ubuntu or macOS) and system type (32-bit or 64-bit). If you're unsure whether to use a 32-bit or 64-bit version, choose the 32-bit version. Proceed to download the JRE. Once downloaded, run the installer. Again, the default settings will work well and you do not need to customize the installation. The wizard will inform you upon completion. To verify that Java was installed correctly, open a command prompt (on Windows) or terminal (on Ubuntu and macOS) and type `java -version`. You should see a message informing you about the Java version you just installed. With Atom and a JRE installed, you're now ready to install the debugger itself.

**Note for macOS users:** In some cases, running `java -version` might return a message informing you that a JDK (Java SE Development Kit) is required. In that case, you must download a JDK and install it before you can proceed. To download a JDK, go to the website mentioned above and choose to download the JDK instead of the JRE. Installing the JDK works the same way as installing the JRE. After installing the JDK, try to verify the Java installation again by opening a terminal and typing `java -version`.

## Installing the debugger package in Atom

Open Atom and go to *File* → *Settings* (on Windows), *Edit* → *Preferences* (on Ubuntu) or *Atom* → *Preferences* (on macOS). The Atom settings will open, with a menu on the left. Choose *Install* to install a new package. We will choose the `levels-debugger-ruby` package. Type `levels-debugger-ruby` into the text box and click on *Packages* to search for the package. Once found, you can install the package by clicking on *Install*.

Please be patient while the package installs. If you do not have the `levels-language-ruby` and `levels` packages installed already, they will be downloaded and installed automatically. The `levels` package contains a terminal which can be used to input and output data. The `levels-language-ruby` package contains the Ruby language definition. Once the installation is complete, you can start a new text file and save it with the `.lrb` ending. Upon saving, the debugger view can be shown by selecting *Packages* → *Levels Debugger Ruby* → *Toggle Debugger View*. The debugger is now installed and ready for use.

## Using the debugger

The debugger view can be toggled by selecting *Packages* → *Levels Debugger Ruby* → *Toggle Debugger View*. By default, it will be displayed on the right, but it can also be moved to the left. On the top of the debugger view you'll see a status message informing you about the current status of the debugger. Status messages are color coded in the following way:

* **Red** - The debugger cannot be used on this level or this language is not supported.
* **Blue** - The debugger is not running, but is available on this level.
* **Yellow** - The debugger is waiting for you to step to the next instruction.
* **Green** - The program being debugged is busy, e.g. because a long running calculation is in progress or because it is waiting for input.
* **Purple** - The debugger has exhausted all available replay information, thereby ending the replay.

The following image shows the debugger view during a debugging session. Below the status message you'll find the control buttons, which will be covered in the following sections. Directly beneath the controls are the table of *Defined Variables* and the *Call Stack*. You can resize the debugger view by placing the cursor on the left of the pane and dragging it left or right.

![Levels Debugger Ruby](https://user-images.githubusercontent.com/26176396/33531533-9c6f21b4-d88e-11e7-9b64-45f0cc4fd74d.png)

You can debug code written on the levels 1 through 3 of the `levels-language-ruby` package. For testing purposes, you can use the following program, which recursively calculates the factorial of a number:

```ruby
# Language: Ruby, Level: Level 3

def factorial(n)
  res = 1;
  for i in 1..n do
    res = res * i;
  end
  return res;
end

x = gets();
result = factorial(x.to_i);
puts("Result: " + result.to_s);
```

### Starting and stopping

To start the debugger, open a `.lrb` file, write a program and then click *Start Debugging*. You may be prompted by your firewall about allowing incoming TCP connections on port 59598 and 59599. These ports are used by the debugger to communicate with the Atom GUI and the program to be debugged. These connections are used only locally, they do not require internet access. Allow these connections in order to use the debugger. Once the TCP connections have been established, the debugger's status will change from stopped (blue) to waiting (yellow).

To stop the debugger, click *Stop Debugging*. This will terminate the program being debugged as well.

### Stepping, stepping over and running to the end of a method

Immediately after the debugger has been started, execution of the debugged program is paused and a yellow marker is placed on the left of the line that the debugger is currently working on. The debugger then waits for you to choose how to navigate through the code. To move by one instruction at a time, choose *Step*. This will allow the program to move on to the next instruction in the code. Once reached, the program will pause again and move the yellow marker to that line.

Stepping through the program in this way allows you to inspect the effect of each instruction, thus facilitating a more thorough understanding of the code. This way of moving through the program is especially helpful when trying to find a coding error (*bug*).

As helpful as stepping on a per instruction base is, it is also time-consuming. Sometimes you may have to step through a long method that you already know works just to get to the code that you suspect contains a bug. In such cases, you can choose to step over a method. Choose *Step Over* right before a method call to skip ahead. Please note that this will not skip the execution of this method entirely. Instead, the code will run until the end of the method without you having to step through it manually. Once the method is finished, you'll be able to continue stepping through the code.

Other times you may have stepped into a method before realizing that you're not interested in stepping through it on a per instruction base. Choose *Run To End Of Method* to allow the debugger to finish execution of this method call without forcing you to step through it manually. This is especially handy if you stepped into a method by mistake or if you find yourself inside a deep recursion.

### Using breakpoints

Another way of navigating through the code is using *breakpoints*. Breakpoints allow you to mark lines within the source code at which you want to pause the program. You can add or remove a breakpoint at a specific line by placing the cursor inside that line and clicking *Toggle Breakpoint*. This will add or remove a blue marker to/from the left of that line, respectively. By choosing *Run To Next Breakpoint* you can then run the program without having to manually step until said breakpoint is encountered (or *hit*). Execution will pause at this point, allowing you to continue using manual stepping. Note that hitting a breakpoint takes precedence over stepping over a method or running to the end of a method, i.e. if a breakpoint is encountered execution always pauses.

You can always choose to run to the next breakpoint, even when you don't have any breakpoints defined. In that case, the program will run to completion. If you want to disable breakpoints without removing them completely, click *Disable All Breakpoints*. Disabled breakpoints can no longer be hit, the debugger ignores them. If you wish to reactivate all breakpoints, choose *Enable All Breakpoints*. You can remove all breakpoints at once by clicking *Remove All Breakpoints*.

### Viewing variables

When a variable definition is encountered during the execution of the program, said variable will be placed in the table of *defined variables*. This table displays the name, value and address of every currently visible variable. A row containing a newly added or changed variable will flash yellow, making it easier to detect changes.

By default, variables are sorted ascending by name. To switch to descending sorting, click the *Variable* column header.

Some names or values may be too long to display inside the table, especially large data structures such as arrays or lists. Such entries will be cut off after a set length and an ellipsis (…) will be displayed where they've been cut off. To view such entries, hover over them to view them in a small tooltip.

Over time, the list of known variables may grow beyond the original size of the table. In that case scroll bars will be displayed to the right of the table, allowing you to scroll to a specific entry in the table.

### Viewing the call stack

Upon entering a method, an entry for this method will be placed on the *call stack*. This entry contains the name of the method and the values of any arguments passed to the method. The call stack contains all calls to methods that have not run to completion. Since it is a stack, the most recent call is always placed on top.

The call stack allows you to trace which method called which, making the program flow more tangible. As with the variable table, calls that are too long to display in the table are cut off. Hover over a call to display it in full.

Next to each call is a *Replay* button. Clicking this button will activate the replay feature, which will be covered next.

### Replaying a call

The replay feature allows you to view a recording of everything that's happened from a specific method call on forward. Sometimes you may encounter an error or unexpected behavior that was caused by an earlier instruction. Using the replay feature, you can return to that instruction to inspect it more closely. Please note that the replay feature only uses recorded data, i.e. using it does not revert the program to an earlier state. In fact, using the replay feature has no impact at all on the program you're currently debugging. The program is not aware that a replay is taking place, it simply waits for you to return from the replay.

A replay can only be started from a method call on forward. To start a replay, click the *Replay* button next to a method call on the call stack. This will suspend the execution of the program being debugged and switch to the replay mode. The status will include a *(Replay)* prefix and a striped background to emphasize that you're working on replay data. Other than that, the debugger will behave just as it does when debugging a live program. All the features discussed before are available and behave as described.

You can stop the replay at any time by choosing *Stop Replay*. Alternatively, you can step through the program until there is no more replay information. This will be signaled by an *End Of Tape* message (purple status). Choose *Stop Replay* to return to live debugging.

You can nest replays as you wish, i.e. you can start a replay within a replay. Please note that *Stop Replay* will always return you to live debugging.

## Troubleshooting

Should you encounter an error or unexpected behavior while using the debugger, you may be able to resolve the problem by following the advice below.

**Ensure level can be debugged:** If the status message reads *Level Not Debuggable* (red background) then the debugger cannot be used on the currently selected language level. For instance, the fourth level defined in the `levels-language-ruby` package cannot be debugged due to technical restrictions. Please switch to a level that can be debugged to use the debugger.

**Restart Atom and/or your computer:** If you encounter an error, please consider restarting Atom and/or your computer and trying again. If the error persists, read on.

**Ensure a Java 8 compliant JRE is installed:** As described above, a Java 8 compliant Java Runtime Environment (JRE) is required to run the debugger. Please ensure that you have a working Java 8 compliant JRE installed by opening a command prompt (on Windows) or a terminal (on Ubuntu or macOS) and typing `java -version`. Note that Java 8 may sometimes be referred to as Java 1.8, i.e. `java version 1.8.0_231` denotes Java 8 Update 231. If you're using macOS and running `java -version` returns a message informing you that a JDK is required, please install a JDK as described above.

**Ensure TCP connections are allowed:** The debugger uses the TCP protocol to communicate with the Atom GUI and the Ruby runtime. If you have a firewall installed, such as the Windows firewall, ensure that it allows TCP connections from your computer (`localhost`) to your computer on TCP ports 59598 and 59599.

**Stop debugger process:** If you have successfully used the debugger in the past but it doesn't start anymore, then the debugger process may have gone into an undefined state. To stop the debugger process, you must stop the Java Virtual Machine (JVM) running the debugger. This will be a process named `java`. To stop it, use the Task Manager (on Windows), System Monitor (on Ubuntu) or Activity Monitor (on macOS). Select the `java` process and choose *end task*, *kill* or *force quit* to end the process. Then try launching the debugger again. If you're unsure about how to stop a process on your computer, you can also reboot your computer to stop the process.

**Uninstall debugger package:** If your error persists, please uninstall the debugger package using the Atom package manager, restart Atom and reinstall the package.

**Open an issue on GitHub:** If none of these tips help and you feel that you have encountered a bug, feel free to open an issue on [GitHub](https://github.com/fhukiel/levels-debugger-ruby/issues) by choosing *New Issue*. Please describe your problem as accurately as you can and include steps to reproduce the error if possible. Note that a free GitHub account is required to create a new issue.