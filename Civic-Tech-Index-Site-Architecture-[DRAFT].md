Civic Tech Index (CTI) uses React, a JavaScript library for building user interfaces, to generate the CTI website. _One sentence summary of site architecture._

This guide provides a description of the folders and files in the [Civic Tech Index repository](https://github.com/civictechindex/CTI-website-frontend) and how to work with them. 

**Helpful documentation if you're new to _insert technology_ or front-end development:**
_example_
* [Jekyll](https://jekyllrb.com/docs/step-by-step/01-setup/) - the CMS we're using


**If you're ready to skip to creating a page:**
[Creating a page for Hack for LA](How-to-create-a-page-on-the-HfLA-website.md) 

### Contents: 
1. [Repository Overview](#repository-overview)
    1. [Configuration Files](#configuration-files)
    2. [React Pages]()
    3. [React Components]()
    4. [Assets](#other-asset-folders)
    5. [Cypress / Testing] ()
    6. [Material-UI] ()
    7. [ESLint / Prettier] ()
    8. [Pages](#pages-files)
    9. [Redirections](#redirections)
3. [Projects](#projects)
4. [Organizations](#projects)
5. [Guide Pages](#guide-pages)
6. [Styling](#styling)
7. [API Endpoints](#api-endpoints)

## Repository Overview
### Configuration Files


### React Pages


### React Components


### Assets


### Cypress / Testing


### Material-UI


### ESLint / Prettier


### Pages


### Redirections


### Github-related folders

* [.github/](https://github.com/hackforla/website/tree/gh-pages/.github/): holds a couple of files that interact with the Github API and help us keep our repo secure and up to date.
* [github-actions](https://github.com/hackforla/website/tree/gh-pages/github-actions): includes a couple of scripts
    * ```action.yml```: contains front matter for pulling Github API data into a JSON with information relating to project contributors and languages used.
    * ```get-project-data.js```: script to run Github API.
    * ```package-lock.json```: JSON with project contributors and languages used in each project.
    * ```package.json```: JSON for dependencies.

## Projects


## Organizations


## Guide Pages


## Styling


#### Why Sass?


#### Sass Basics Summary


### Styling Files


#### Main.scss and Normalize.scss Files


#### Components


#### Elements


#### Layouts


#### Variables

## API Endpoints
