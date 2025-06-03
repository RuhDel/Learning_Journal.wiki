# Offensive Security Intro 
## What is Offensive Security?
"To outsmart a hacker, you need to think like one."

This is the core of "Offensive Security." It involves breaking into computer systems, exploiting software bugs, and finding loopholes in applications to gain unauthorized access. The goal is to get a better understanding on hacker tactics and enhance our system defenses. 

Offensive Security - The process where you simulate a hacker's actions to find vulnerabilities in a system. 

## First hack
### Briefing
My goal is to find a way to hack the FakeBank application that was provided to steal money. One of the easiest ways we can try to hack the app is by finding **hidden features** in the application. Sometimes, apps will expose sensitive functionality to users via secret URLs. If we can find them, we might be able to perform actions that a regular user is not supposed to do. 

To find these URLs, we use a cool called `dirb`. This tool uses a **brute-force** approach, by taking a **list of potential page names** and testing one by one if they exist in your website. This approach works because people use predictable names a lot of the times. 

### Opening A Terminal 
A terminal is also known as a **command line**. It is a program that allows us to send text-based commands to a computer. A lot of hacking tools, including `dirb` need to be executed from a terminal. 

### Using dirb to Find Hidden Pages
Using dirb is simple. Using the terminal, we can use its command followed with the URL of the website you want to brute-force. 

The information provided after running the command are as follows: 
* The first selection of the output tells us the URL_BASE we scanned, which is just the URL we gave the tool. It also shows the location of the wordlist file used by the tool, which contains common page names that will be tested during the brute-force attack. 
* The lines starting with a + sign are the results of the scan. In my case, dirb was able to find two URLs for me. 