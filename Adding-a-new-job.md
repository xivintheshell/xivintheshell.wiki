This page (wip) walks you throThis page (wip) walks you through the process of adding a new job to FFXIV in the Shell.

# Setup
This document assumes basic familiarity with Typescript + nodejs. Run `npm install` to pull dependencies and get started.

`npm start` will start a webpack server, and open the latest version of the page at `localhost:3000` by default. Any changes you make to code will be reflected live.

`npm test` runs our humble test suites.

`npm build` produces the minified artifacts necessary to deploy the site. The site is all static JS + image assets, so you theoretically can just move the output files to a webserver/cloud deployment service of your choice and it will work out of the box.

# High-Level Project Structure
The `src` folder is split into three broad subfolders:
- `Components`: `*.tsx` files that describe the frontend and rendering logic
- `Controller`: maintains simulation state, I/O, and forces rendering updates outside the react lifecycle when necessary
- `Game`: describes game skills and other job-specific logic

All logic is routed through the global `controller` object, exported by `Controller/Controller.ts`. This is not very idiomatic React, and logic should avoid using it when possible as it lives outside of the React lifecycle.

When adding a new job, the majority of your changes will occur in `Components/Jobs/JOB_NAME.tsx` and `Game/Jobs/JOB_NAME.ts`. You will also need to change some parts of `Controller/Controller.ts` to glue these elements together; if you make changes to implement additional game systems/features, you will likely need to touch other files as well.

# Implementing a New Job
## Downloading Assets

## Declaring a Job
### Describing Buffs and Resources
### Adding Job Gauge and State
### Adding Skills
### Writing Tests
### Display Logic
### Gluing it All Together

## Non-Code Stuff
ugh the process of adding a new job to FFXIV in the Shell.