# Ocean Navigator: Deployment Procedure for Production Platform

This page is to describe the process of committing, merging, code reviews and Deployment to the main server.

## Deployment Approval (2 options):

Option 1: Small scale changes (e.g. UI changes, etc.)

* Suggested reviewers: Nabil, Jeffrey, Clyde, Vanessa, Fraser

Option 2: Development changes (e.g. compare dataset to dataset,
on the fly Class 4)

* Suggested reviewers: Nabil, Jeffrey, Clyde, Vanessa, Fraser, Ocean
  Navigator Research WG, other expertise as required

* Suggested testing time required?

**Preferred Deployment day**: Monday

## Deployment Procedure:

1. Update code on local workstation; commit changes in a
   **development** branch in the Git repository

2. Reviewers test Ocean Navigator running from local workstation

3. Push changes to a **development** branch on the central Git
   repository (hosted on GitHub)

4. Merge changes to the **master** branch on the central Git repository and set version name using [Semantic Versioning](http://semver.org/). 

5. Pull the updates to the production computer Dory (note the datasetconfig.cfg file seems to be in a git ignore so the dory version is a little different than the git hub version) 

6. Re-generate the JavaScript files (if necessary) on Dory

7. Restart uWSGI-Emperor on Dory 

## Cronjobs 
New scripts should be placed in the scripts folder and if they are to be run from a cron job they should be put in  /etc/cron.d/ocean_navigator where possible. (keep password and security sensitive information off git hub) 