# 🚀 Introduction to GitHub

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![GitHub Skills](https://img.shields.io/badge/GitHub-Skills-blue.svg)](https://github.com/skills)
[![Beginner Friendly](https://img.shields.io/badge/Beginner-Friendly-green.svg)](https://github.com/skills)

_Get started using GitHub in less than an hour with this hands-on, interactive learning experience!_

---

## 📑 Table of Contents

- [About](#-about)
- [Features](#-features)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [How to Use This Repository](#how-to-use-this-repository)
- [Repository Structure](#-repository-structure)
- [Learning Path](#-learning-path)
  - [Step 1: Create a Branch](#step-1-create-a-branch)
  - [Step 2: Commit a File](#step-2-commit-a-file)
  - [Step 3: Open a Pull Request](#step-3-open-a-pull-request)
  - [Step 4: Merge Your Pull Request](#step-4-merge-your-pull-request)
- [Contributing](#-contributing)
- [Resources](#-resources)
- [Support](#-support)
- [License](#-license)
- [Acknowledgments](#-acknowledgments)

---

## 📖 About

Welcome to **Introduction to GitHub**! This repository is an interactive learning course designed to teach you the fundamentals of GitHub and collaborative software development. Whether you're a complete beginner or looking to refresh your Git and GitHub skills, this course will guide you through the essential concepts and workflows used by millions of developers worldwide.

### 🎯 Learning Objectives

By completing this course, you will:

- ✅ Understand what GitHub is and why it's essential for modern development
- ✅ Learn the fundamentals of Git version control
- ✅ Create and manage branches for safe, isolated development
- ✅ Make commits to track your project changes
- ✅ Open pull requests to propose and discuss changes
- ✅ Merge changes to integrate your work into the main project
- ✅ Create your first GitHub profile README

### 🌟 What is GitHub?

GitHub is a collaboration platform that uses [Git](https://docs.github.com/get-started/quickstart/github-glossary#git) for versioning. It's one of the most popular platforms for sharing and contributing to [open-source](https://docs.github.com/get-started/quickstart/github-glossary#open-source) software, with over 100 million developers using it to build, maintain, and collaborate on projects.

📺 [Watch: What is GitHub?](https://www.youtube.com/watch?v=pBy1zgt0XPc)

---

## ✨ Features

This interactive course teaches you:

- **🌿 Branching** - Create parallel versions of your code to work safely
- **💾 Committing** - Save and track changes to your project
- **🔄 Pull Requests** - Propose, review, and discuss changes with collaborators
- **🔀 Merging** - Integrate approved changes into your main codebase
- **📝 Profile README** - Create your developer profile to showcase your work
- **🤖 GitHub Actions** - Automated workflows that guide your progress
- **📚 Best Practices** - Learn industry-standard development workflows

---

## 🚦 Getting Started

### Prerequisites

Before you begin, you'll need:

- A [GitHub account](https://github.com/signup) (free)
- A web browser (Chrome, Firefox, Safari, or Edge)
- Basic familiarity with web navigation
- **No coding experience required!** This course is designed for complete beginners.

### How to Use This Repository

1. **Fork or Use This Repository**
   - If this is a template, click "Use this template" to create your own copy
   - Or fork this repository to your GitHub account

2. **Follow the Steps in Order**
   - Start with Step 1 and progress through each step sequentially
   - Each step builds on the previous one

3. **Work at Your Own Pace**
   - Take as much time as you need to understand each concept
   - The course automatically progresses when you complete each activity

4. **Keep Two Tabs Open**
   - One tab for reading instructions
   - Another tab for working in your repository

5. **Wait for Automation**
   - After completing each step, wait ~20 seconds and refresh the page
   - [GitHub Actions](https://docs.github.com/en/actions) will automatically update the instructions

---

## 📂 Repository Structure

```
.
├── .github/
│   ├── steps/              # Step-by-step instructions for each lesson
│   │   ├── 0-welcome.md
│   │   ├── 1-create-a-branch.md
│   │   ├── 2-commit-a-file.md
│   │   ├── 3-open-a-pull-request.md
│   │   ├── 4-merge-your-pull-request.md
│   │   └── X-finish.md
│   └── workflows/          # Automated GitHub Actions workflows
├── images/                 # Screenshots and visual guides
├── LICENSE                 # MIT License
└── README.md              # This file - main course instructions
```

**Key Directories:**
- **`.github/steps/`** - Contains detailed instructions for each step of the course
- **`.github/workflows/`** - Automated workflows that track your progress and update instructions
- **`images/`** - Visual aids and screenshots to help you navigate GitHub's interface

---

## 🎓 Learning Path

### Step 1: Create a Branch

_Welcome to "Introduction to GitHub"! 👋_

#### What You'll Learn

**What is a repository?** A [repository](https://docs.github.com/get-started/quickstart/github-glossary#repository) is a project containing files and folders. A repository tracks versions of files and folders. For more information, see "[About repositories](https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories)".

**What is a branch?** A [branch](https://docs.github.com/en/get-started/quickstart/github-glossary#branch) is a parallel version of your repository. By default, your repository has one branch named `main` which is considered the definitive branch. Creating additional branches allows you to copy the `main` branch and safely make changes without disrupting the main project.

Branches allow you to separate your work from the `main` branch. In other words, everyone's work is safe while you contribute. For more information, see "[About branches](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-branches)".

**What is a profile README?** A [profile README](https://docs.github.com/account-and-profile/setting-up-and-managing-your-github-profile/customizing-your-profile/managing-your-profile-readme) is essentially an "About me" section on your GitHub profile where you can share information about yourself with the community. GitHub shows your profile README at the top of your profile page.

![profile-readme-example](/images/profile-readme-example.png)

#### ⌨️ Activity: Your First Branch

1. Open a new browser tab and navigate to your newly made repository. Work on the steps in your second tab while you read the instructions in this tab.

2. Navigate to the **< > Code** tab in the header menu of your repository.

   ![code-tab](/images/code-tab.png)

3. Click on the **main** branch drop-down.

   ![main-branch-dropdown](/images/main-branch-dropdown.png)

4. In the field, name your branch `my-first-branch`. In this case, the name must be `my-first-branch` to trigger the course workflow.

5. Click **Create branch: my-first-branch** to create your branch.

   ![create-branch-button](/images/create-branch-button.png)

   The branch will automatically switch to the one you have just created. The **main** branch drop-down bar will reflect your new branch and display the new branch name.

6. Wait about 20 seconds then refresh this page (the one you're following instructions from). [GitHub Actions](https://docs.github.com/en/actions) will automatically update to the next step.

---

### Step 2: Commit a File

_You created a branch! 🎉_

Creating a branch allows you to edit your project without changing the `main` branch. Now that you have a branch, it's time to create a file and make your first commit!

#### What You'll Learn

**What is a commit?** A [commit](https://docs.github.com/pull-requests/committing-changes-to-your-project/creating-and-editing-commits/about-commits) is a set of changes to the files and folders in your project. A commit exists in a branch. For more information, see "[About commits](https://docs.github.com/en/pull-requests/committing-changes-to-your-project/creating-and-editing-commits/about-commits)".

#### ⌨️ Activity: Your First Commit

The following steps will guide you through committing a change on GitHub. A commit records changes in renaming, changing content within, creating a new file, and any other changes made to your project.

> **Note:** `.md` is a file extension that creates a Markdown file. Learn more about Markdown by visiting "[Basic writing and formatting syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)" or by taking the "[Communicating using Markdown](https://github.com/skills/communicate-using-markdown)" Skills course.

1. On the **< > Code** tab in the header menu of your repository, make sure you're on your new branch `my-first-branch`.

2. Select the **Add file** drop-down and click **Create new file**.

   ![create new file option](/images/create-new-file.png)

3. In the **Name your file...** field, enter `PROFILE.md`.

4. In the **Enter file contents here** area, copy the following content to your file:

   ```
   Welcome to my GitHub profile!
   ```

   ![profile.md file screenshot](/images/my-profile-file.png)

5. Click **Commit changes...** in the upper right corner above the contents box. For commits, you can enter a short commit message that describes what changes you made. This message helps others know what's included in your commit. GitHub offers a simple default message, but let's change it slightly for practice. First, enter `Add PROFILE.md` in the first text-entry field titled "Commit message".

   ![screenshot of adding a new file with a commit message](/images/commit-full-screen.png)

6. In this lesson, we'll ignore the other fields and click **Commit changes**.

7. Wait about 20 seconds then refresh this page (the one you're following instructions from). [GitHub Actions](https://docs.github.com/en/actions) will automatically update to the next step.

---

### Step 3: Open a Pull Request

_Nice work making that commit! ✨_

Now that you have made a change to the project and created a commit, it's time to share your proposed change through a pull request!

#### What You'll Learn

**What is a pull request?** Collaboration happens on a [pull request](https://docs.github.com/en/get-started/quickstart/github-glossary#pull-request). The pull request shows the changes in your branch to other people and allows people to accept, reject, or suggest additional changes to your branch. In a side-by-side comparison, this pull request is going to keep the changes you just made on your branch and propose applying them to the `main` project branch. For more information, see "[About pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)".

#### ⌨️ Activity: Create a Pull Request

You may have noticed after your commit that a message displayed indicating your recent push to your branch and providing a button that says **Compare & pull request**.

![screenshot of message and button](/images/compare-and-pull-request.png)

To create a pull request automatically, click **Compare & pull request**, and then skip to step 6 below. If you don't click the button, the instructions below walk you through manually setting up the pull request.

1. Click on the **Pull requests** tab in the header menu of your repository.
2. Click **New pull request**.
3. In the **base:** dropdown, make sure **main** is selected.
4. Select the **compare:** dropdown, and click `my-first-branch`.

   ![screenshot showing both branch selections](/images/pull-request-branches.png)

5. Click **Create pull request**.
6. Enter a title for your pull request. By default, the title will automatically be the name of your branch. For this exercise, let's edit the field to say `Add my first file`.
7. The next field helps you provide a description of the changes you made. Here, you can add a description of what you've accomplished so far. As a reminder, you have: created a new branch, created a file, and made a commit.

   ![screenshot showing pull request](/images/Pull-request-description.png)

8. Click **Create pull request**. You will automatically be navigated to your new pull request.
9. Wait about 20 seconds then refresh this page (the one you're following instructions from). [GitHub Actions](https://docs.github.com/en/actions) will automatically update to the next step.

> **Note:** You may see evidence of GitHub Actions running on the tab with the pull request opened! The image below shows a line you might see on your pull request after the Action finishes running.
>
> ![screenshot of an example of an actions line](/images/Actions-to-step-4.png)

---

### Step 4: Merge Your Pull Request

_Nicely done! 😎_

You successfully created a pull request. You can now merge your pull request.

#### What You'll Learn

**What is a merge?** A [merge](https://docs.github.com/en/get-started/quickstart/github-glossary#merge) adds the changes in your pull request and branch into the `main` branch. For more information about merges, see "[Merging a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/merging-a-pull-request)".

As noted in the previous step, you may have seen evidence of GitHub Actions running which automatically progresses your instructions to the next step. You'll have to wait for it to finish before you can merge your pull request. It will be ready when the merge pull request button is green.

![screenshot of green merge pull request button](/images/Green-merge-pull-request.png)

#### ⌨️ Activity: Merge the Pull Request

1. Click **Merge pull request**.
2. Click **Confirm merge**.
3. Once your branch has been merged, you don't need it anymore. To delete this branch, click **Delete branch**.

   ![screenshot showing delete branch button](/images/delete-branch.png)

4. Wait about 20 seconds then refresh this page (the one you're following instructions from). [GitHub Actions](https://docs.github.com/en/actions) will automatically update to the next step.

> **Note:** Check out the **Finish** step to see what you can learn next!

---

## 🎉 Finish

_Congratulations, you've completed this course and joined the world of developers!_

<img src="https://octodex.github.com/images/collabocats.jpg" alt="celebrate" width="300" align="right">

### 📝 What You Learned

Here's a recap of your accomplishments:

- ✅ You learned about GitHub, repositories, branches, commits, and pull requests
- ✅ You created a branch, a commit, and a pull request
- ✅ You merged a pull request
- ✅ You made your first contribution! 🎉

### 🚀 What's Next?

**Create Your Profile README:**

1. Make a new public repository with a name that matches your GitHub username
2. Create a file named `README.md` in its root
3. Edit the contents of the `README.md` file
4. If you created a new branch for your file, open and merge a pull request on your branch
5. Share your thoughts about this course [in our discussion board](https://github.com/orgs/skills/discussions/categories/introduction-to-github)

**Continue Learning:**

- 🎓 [Take another GitHub Skills course](https://github.com/skills)
- 📖 [Read the GitHub Getting Started docs](https://docs.github.com/en/get-started)
- 🎒 [Student Developer Pack](https://education.github.com/pack) - Free tools for students
- 🔍 [GitHub Explore](https://github.com/explore) - Find projects to contribute to

---

## 🤝 Contributing

We welcome contributions to improve this course! Here's how you can help:

### Ways to Contribute

- 🐛 **Report Issues** - Found a bug or unclear instruction? [Open an issue](https://github.com/orgs/skills/discussions/categories/introduction-to-github)
- 💡 **Suggest Improvements** - Have ideas to make this course better? Share them in our discussion board
- 📝 **Improve Documentation** - Found a typo or want to clarify something? Submit a pull request
- 🌍 **Translate** - Help make this course accessible in other languages

### Pull Request Guidelines

1. Fork this repository
2. Create a new branch for your changes (`git checkout -b feature/improvement`)
3. Make your changes and commit them with clear, descriptive messages
4. Push to your fork and submit a pull request
5. Wait for review and address any feedback

Please ensure your contributions align with the course's beginner-friendly approach and maintain consistency with existing content.

---

## 📚 Resources

### Official GitHub Documentation

- 📖 [GitHub Docs](https://docs.github.com/) - Comprehensive GitHub documentation
- 🎓 [GitHub Skills](https://skills.github.com/) - Interactive courses like this one
- 📺 [GitHub YouTube Channel](https://www.youtube.com/github) - Video tutorials and guides
- 💬 [GitHub Community Forum](https://github.community/) - Ask questions and get help

### Git and Version Control

- 📘 [Pro Git Book](https://git-scm.com/book/en/v2) - Free comprehensive guide to Git
- 🎮 [Learn Git Branching](https://learngitbranching.js.org/) - Interactive Git tutorial
- 📝 [Git Cheat Sheet](https://education.github.com/git-cheat-sheet-education.pdf) - Quick reference guide

### Markdown

- ✍️ [Basic Markdown Syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
- 📝 [Markdown Guide](https://www.markdownguide.org/) - Comprehensive Markdown reference
- 🎨 [GitHub Flavored Markdown](https://github.github.com/gfm/) - GitHub's Markdown specification

### Additional Learning

- 🌟 [GitHub Learning Lab](https://lab.github.com/) - More interactive courses
- 🎓 [GitHub Education](https://education.github.com/) - Resources for students and teachers
- 🔐 [GitHub Security](https://docs.github.com/en/code-security) - Learn about code security

---

## 💬 Support

Need help? Here are your options:

### Get Help

- 💭 **Discussion Board** - [Post in our discussion board](https://github.com/orgs/skills/discussions/categories/introduction-to-github) for course-related questions
- 📧 **GitHub Support** - [Contact GitHub Support](https://support.github.com/) for account or technical issues
- 🔍 **Search Issues** - Check if your question has already been answered in the [Issues section](https://github.com/skills/introduction-to-github/issues)

### Community Resources

- 🌐 **GitHub Community Forum** - [Join discussions](https://github.community/) with other GitHub users
- 💬 **Discord/Slack Communities** - Many tech communities have channels dedicated to Git and GitHub
- 📱 **Social Media** - Follow [@GitHub](https://twitter.com/github) on Twitter for updates and tips

### Status and Updates

- 🟢 **GitHub Status** - [Check GitHub Status](https://www.githubstatus.com/) if you're experiencing issues
- 📰 **GitHub Blog** - [Stay updated](https://github.blog/) with the latest GitHub news and features

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

### What This Means

The MIT License is a permissive license that allows you to:

- ✅ Use this course for personal or commercial purposes
- ✅ Modify and adapt the content
- ✅ Distribute copies
- ✅ Include in your own projects

The only requirements are:

- 📋 Include the original copyright notice
- 📋 Include the license text

---

## 🙏 Acknowledgments

### Credits

- 🏢 **GitHub Skills Team** - For creating and maintaining this excellent learning resource
- 👥 **GitHub Community** - For feedback and contributions that improve this course
- 🎨 **GitHub Octocats** - For the delightful mascots and imagery

### Built With

- 🤖 **GitHub Actions** - Automated workflows for progress tracking
- 📝 **Markdown** - Simple, readable documentation format
- ❤️ **Open Source** - Community-driven development

### Inspiration

This course is part of the [GitHub Skills](https://skills.github.com/) initiative, designed to help developers of all skill levels learn GitHub through hands-on practice.

---

<div align="center">

**Ready to start your GitHub journey? 🚀**

[Get Started](#-getting-started) | [View Course Steps](#-learning-path) | [Get Support](#-support)

Made with ❤️ by the GitHub Skills Team

© 2024 GitHub • [Code of Conduct](https://www.contributor-covenant.org/version/2/1/code_of_conduct/code_of_conduct.md) • [MIT License](https://gh.io/mit)

</div>
