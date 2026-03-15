# The Noob's Guide to Git and GitHub

Welcome! If you're completely new to version control, this guide will walk you through what Git and GitHub actually are, and how to start using them day-to-day.

## The Absolute Basics

### What is Git?
Imagine if you were writing a very important essay, and every 30 minutes you made a copy of the file and saved it as "essay_v1.docx," "essay_v2.docx," "essay_final.docx," "essay_final_REAL.docx." 

Git is a program that does exactly that, but intelligently, automatically, and smoothly for code. It's a "Version Control System." It tracks changes to your text files over time so you have a complete history of everything you've ever done. If you break your code, you can use Git to go back in time to when it worked.

### What is GitHub?
If Git is the program running on your local computer, **GitHub** is a website. It is essentially Google Drive for your Git projects. By uploading your Git history to GitHub, you create a remote backup, and you make it easy to share your code with other people so they can download it or collaborate with you.

---

## 5 Steps to Using Git Daily

Here is the exact workflow you will use 99% of the time you write code.

### 1. Initialize (The Beginning)
When you start a brand new project on your computer, Git isn't tracking it by default. You have to tell Git, "Hey, please start keeping track of files in this folder."

**The command:**
`git init`

*(You only do this once per project!)*

---

### 2. Check the Status (What's going on?)
You've been typing some code. You want to see what Git thinks about your files. Are there new files? Modified files?

**The command:**
`git status`

It will show you files in **red** if they are changed but Git hasn't been told to save them yet.

---

### 3. Add to Staging (Getting ready to save)
Git doesn't automatically save every single keystroke. You have to tell it *which* changed files you actually want to save in the next "checkpoint". This process is called **staging**.

**The command:**
`git add [filename]` (To add a specific file)
or
`git add .` (To add literally every changed file in your folder)

If you type `git status` again, the files will now be **green**, meaning they are queued up and ready to be officially saved.

---

### 4. Commit (Making the checkpoint)
A "commit" is the actual snapshot or "checkpoint" of your code. You must always attach a short message explaining what you changed so that your future self (or teammates) knows what happened.

**The command:**
`git commit -m "Added a cool new feature"`

Your code is now officially saved in your local Git history.

---

### 5. Push (Sending it to GitHub)
Your checkpoint is safe on your computer, but GitHub doesn't know about it yet. You need to "push" your changes up to the cloud.

If you already connected your local folder to a GitHub repository, the command is simple.

**The command:**
`git push origin main`
*(Where "origin" is the default name for your GitHub repo, and "main" is the default name for your main branch)*

---

## Summary of Your Daily Loop
Whenever you sit down to code, you will repeat these steps:
1. Make some changes in your code editor.
2. `git add .` *(Queue up the changes)*
3. `git commit -m "Describe what I did"` *(Save the checkpoint)*
4. `git push origin main` *(Send it to the internet)*

That's it! If you master those four commands, you've mastered 90% of what software engineers do with Git every day.
