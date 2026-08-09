# Introduction

<img width="500" height="500" alt="ciya-logo-wiki" src="https://github.com/user-attachments/assets/cea15fa0-c6de-447f-b79e-aab8de82c565" />

Welcome to Ciya Wiki. Today, we'll learn about turning the binary into packages. Many people think turning it into a package
takes a really long time, but it's only true if you're doing it the manual way. But if you need to ship it in as
little time as possible. You need a tool, or what I use: **FPM** (aka. Effing Package Management). It's a tool to easily create
packages more easily and faster.

## Guide:
If you already have fpm, then congrats! But before that, double-check everything first by typing this command:

```bash
fpm --version
```

If it prints out a version like my current one: `1.17.0` then you're good to go. Otherwise, if it doesn't have it or gives you an error, then type:

```bash
gem install fpm
```

Or go to the website here: https://fpm.readthedocs.io/en/latest/installation.html

If you already have fpm, then here's the command to use it:

```bash
fpm -s dir -t <package name> -n ciya-linux -v <version> /path/to/local/file=/usr/bin/file
```

If the package name is not supported. You may need to find it from the official website of the distro or just
fact-check it yourself.

## Q&A

I hope the guide helps, but if you have any problems or have anything to ask, I'll reply in a few hours to a few days later. 
But, hope you have a good day =).

The original creator, Johnryzon Z. Abejero

Contributor:
 * Nguyễn Phước Thành Lâm