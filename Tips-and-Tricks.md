# Tips and Tricks

*An opinionated guide on using your computer effectively, by Jeffrey*

For a professional chef, the knife and cutting board are an extension of the body. An experienced pilot doesn't think twice about where to find a control in a cockpit. And likewise, an effective computer programer is intimately familiar with their tool -- the computer -- and can easily get it do precisely what they want!

As protein designers, computers help us with many aspects of our job. I think it is worth learning how to use them well, to become comfortable commanding them, to exploit them to the most of their capacity. The most powerful way to interface with a computer is in its native language -- text, files, code -- in a text-based terminal.

The terminal is a powerful tool, but the learning curve is steep. It is an advanced racecar, not a Honda Civic. It is hard to use at first, but once you have mastered it, it is incredibly powerful!

The trick to learning how to use the terminal is this. The first time you want to do something with a computer (say, ask it how many lines are in a file?) it may take a bit of effort (hm, google tells me there is this command `wc -l`, where "wc" means "word count" and "l" means "lines"). The next few times you enter that command it may start to come more naturally (oh yeah, I remember typing it before!); after a while it becomes muscle memory in your fingers. And once you have become familiar with it, you can starting being creative and using that command as a module in new ways. A recent example is this: I was processing 100 pdb files and waiting for the results to show up under my `output/` directory. To see how many tasks were done, I wanted to count how many files in that directory -- so I listed each file in `output/` and told the computer to count how many lines there were in total. I typed the command `ls output/ | wc -l`. This incantation --- terse and arcane --- gave exactly the information I wanted!

You can pick up these tips and tricks one small task at a time. Be aware of what you want the computer to do and of how you are telling it to do it for you. Ask around if there is a way to do it efficiently! Google is your best friend. Often you don't even know what a computer can do for you until you explore and learn!

Most repetitive tasks can be automated. If you find yourself doing the same thing over and over again, consider asking, "is there a way to get the computer to do this automatically for me?" More often than not there is! The advantage of a computer is that it can perform repetitive, menial tasks with much greater reliability than a human. Once you offload a computer to automatically do something for you, you can save mental capacity to do more interesting, creative endeavors.

Here is another example story:

* The first time I logged in to the workstation, I had to type the command `ssh jchang@np1.in.hwlab` and then enter in my password. Since this is a task I do often, I would like to avoid the mental energy of doing this every time. I asked, "is there a way to automate this?" After some google searches, I learned that:
    * I can avoid typing my password by setting an [ssh key](https://www.ssh.com/academy/ssh-keys). (In the process I got to learn about public key cryptography!)
    * Many other computer programs -- such as `rsync` or `scp` for copying files from one computer to another -- rely on `ssh` to communicate between client and server, so if you set up an ssh key, you will also be able to automatically use these programs without typing a password either. There is a great synergy to the design of UNIX systems!
* After more googling, I learned that I can save even more time. I can avoid typing the entire username and hostname by creating a file called `~/.ssh/config` with the following lines:

    ```
    Host workstation
        HostName npl1.in.hwlab
        User jchang
    ```

    This tells the `ssh` prgram that the word `workstation` is an alias for using my username `jchang` to log into a server with hostname `npl1.in.hwlab` -- so I can type `ssh workstation` instead of `ssh jchang@np1.in.hwlab`.
    * Many other UNIX programs also rely on configuration files written in plain-text formatted in a special way. This is how computers most naturally interface with humans -- in human-readable language, but in a particular format that the computer is programmed to recognize. If you want to modify a program in a certain way, often the answer is just a google search away!

## Introduction to the UNIX philosophy

Coming soon

## Useful softwares and commands

Coming soon

## Workflow between laptop, workstation, and o2

Coming soon
