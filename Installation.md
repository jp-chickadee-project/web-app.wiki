## Prerequisites
* [Git](https://git-scm.com/) — a version control system
* [Node.JS](https://nodejs.org/en/) `8.11.4 LTS` — a JavaScript run-time environment with lots of libraries
* [canary](https://github.com/jp-chickadee-project/canary) — CRUD API for the website
* [albatross](https://github.com/jp-chickadee-project/albatross) — Analytics API for the website

## Getting the source
1. Navigate to where you'd like to save the project
1. run `git clone https://github.com/jp-chickadee-project/chickadee-frontend.git`

## Install project dependencies
1. Navigate to inside the project
1. Run `npm install`

## Final setup
1. Copy and rename `config.example.js` in the `src` folder to `config.js`
1. Edit `config.js` to match the ports that your local instances of `canary` and `albatross` are running.