# NYC Tax Lot Selector (BBL List Generator)
This is a simple map-based tool for selecting multiple NYC tax lots and downloading a CSV/SHP file with their BBLs (Borough/Block/Lot).

Built with Department of City Planning's Business Improvement Division, this tool's primary purpose is to complement other information systems that require a list of affected tax lots to describe a study area, rezoning, or other area of interest.  Instead of a more manual process using desktop GIS software, this tool allows the user to quickly identify the lots in their area of interest through a simple, open web interface.  The user can select those lots that are within the area of interest, and quickly download the lot identifiers as machine-readable data.  

![image](https://user-images.githubusercontent.com/409279/34119049-c32cad06-e3ee-11e7-994b-bea85de03cfc.png)

## How we work

[NYC Planning Labs](https://planninglabs.nyc) takes on a single project at a time, working closely with our customers from concept to delivery in a matter of weeks.  We conduct regular maintenance between larger projects.  

## How you can help

In the spirit of free software, everyone is encouraged to help improve this project.  Here are some ways you can contribute.

- Comment on or clarify [issues](link to issues)
- Report [bugs](link to bugs)
- Suggest new features
- Write or edit documentation
- Write code (no patch is too small)
  - Fix typos
  - Add comments
  - Clean up code
  - Add new features

**[Read more about contributing.](CONTRIBUTING.md)**

## Requirements

You will need the following things properly installed on your computer.

- [Git](https://git-scm.com/)
- [Node.js](https://nodejs.org/) (with NPM) **version listed in nvmrc**

## Local development

- Clone this repository `git clone https://github.com/NYCPlanning/labs-tax-lot-selector.git`
- Navigate to the project directory and start a local webserver
  - `cd labs-tax-lot-selector && python3 -m http.server 8000`
- Open the site in your browser at `http://localhost:8000`

## Architecture

This is a simple HTML/CSS/JS frontend mapping tool that interacts with NYC PLUTO data hosted on a Carto server.  The client-side mapping technology is mapbox GL JS.  The Carto server provides vector tiles for NYC's MapPLUTO dataset, and also handles the file downloads based on the user's selection.  

## Deployment

Deploy with dokku:
Create git remote `dokku` if you haven't already `git remote add dokku dokku@{domain}:lotselector`.
Push `master` `git push dokku master`

## Block Labels
This repo is using `dof_dtm_block_centroids`. Centroids are calculated via an Esri tool as part of our ETL pipeline, which eventually publishes the dataset to Digital Ocean.

## Contact us

You can find us on Twitter at [@nycplanningtech](https://twitter.com/nycplanningtech), or comment on issues and we'll follow up as soon as we can. If you'd like to send an email, use [opensource_dl@planning.nyc.gov](mailto:opensource_dl@planning.nyc.gov)
