# Introduction

<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/8b5c31b0-373e-4d8f-8345-559cf20b9867" />

In this project, 3 branches are serving different purposes. The main branch is where the current version's tested and proven bug-free and serves as stable. Where as the other 2 branches are used for developing the application. When you have modern IDEs, I prefer going to the development branch but if you use a traditional code editor such as neovim then It is highly recommended to use the minimalist branch.

In this page, you are expected to learn on how to develop in the minimalist branch.

## What will you learn in this page?
* Editing on the minimalist branch
* Merging the minimalist branch to the default main branch

# Editing inside the minimalist branch
While you see many other software repos using just 1-2 branches, this project uses 3 of them.
To edit the minimalist branch, you'll have to switch to it by running:

```bash
$ git switch minimalist
```

You'll see that we're using git with the switch command today. It is mostly common sense but the switch command switches the HEAD to a branch in the repo.

When you finished editing something, you have to commit it by running:

```bash
$ git add . # Adds the local changes to git's metadata
$ git commit -m "<commit_message>" # Make sure to replace "<commit_message>" by your real message
```

Then you apply permissions to a script names `mergeto_dev.sh`:

```bash
$ chmod +x ./scripts/mergeto_dev.sh
```

And run it to merge your local changes directly into main(the script may update to merge into the development branch instead of main):

```bash
$ ./scripts/mergeto_dev.sh
```

That's all, I hope it helped