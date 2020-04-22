Welcome to the language-platform wiki! This wiki is the main source of documentation for contributors and who wants to work with the liguaSphere project.

## Navigation

1. [About LinguaSphere](#LinguaSphere)
2. [Contribute](#Contribute)
3. [Installation](#Installation)
4. [How to Use](#HowtoUse)
5. [Technologies](#Technologies)

## LinguaSphere

This repository is created for the final project of Hack Your Future Belgium using technologies such as MongoDB, Express, NodeJS, and ReactJS. It is our first attempt to build a full-stack web application. We aimed to create, explore and run a web app in a development environment, then deploying it to the production environment by applying the [Test-Driven-Development](https://www.freecodecamp.org/news/test-driven-development-what-it-is-and-what-it-is-not-41fa6bca02a2/) approach. 

LinguaSphere shows you available volunteer jobs or internships according to your language, location, and field preferences. Our target group is mostly immigrants and all language learners that (might have a work background in their homeland) searching for jobs here in Belgium. We aimed to meet the employers who in need of skillful people but because of the language barrier 

## Contribute

We have 6 contributors in this repository. Our rules are simple:

1. Open an [issue](https://github.com/akbelcolak/language-platform/issues) to work on or assign yourself on an issue that already exists.
2. Use labels on the issues to point what is that issue about and the urgency of the issue etc.
3. Work on branches, not in master.
4. When pulling requests, at least one of the contributors has to review the changes, and all the conflicts must be solved so that you can merge your branch to master.

If you like to contribute to add new features, reporting a bug, share new ideas; please let us know via 

## Installation

To clone and run this application, you'll need Git and Node.js (which comes with npm) installed on your computer. From your command line:

- Clone this repository

  - $ git clone <https://github.com/akbelcolak/language-platform>

- Go into the repository

  - $ cd language-platform

- Install dependencies for backend

  - $ npm install

- Go into the client folder and Install dependencies for frontend

  - $ cd client
  - $ npm install

- Create a file named *config* on the root folder

  - $ cd language-partner
  - $ touch jest.config.js

- Create a file named .env on the root folder

  - $ touch .env

- Run the app
  - $ npm start

To see the basic file structure with all the necessary files and code in it for Continues Deployment you can visit this [Repo](https://github.com/HackYourFutureBelgium/organized-for-deployment) from *colevandersWands*.

## How to Use

- After the installation, open a new branch:

  - $ git checkout -b <branch name>


- Work on that branch to add new features or fix an issue. Commit and push your changes

  - $ git add .
  - $ git commit -m "added a new feature to .."
  - $ git push origin <branch-name>

- Send a pull request: Once your work on a branch is complete and is ready to be merged into the master branch, [create a pull request on GitHub](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request).

## Technologies

* React
* React-redux
* axios
* Node.js
* loopback 3
* mongodb(mlab , robo3T)
* Heroku
* bootstrap 4
* matrial-ui
* ES6

