# Use Case : Download and Install Packages

## Data

## Main Scenario
1. The system will prompt for [SuperUser](https://github.com/anupam-git/nx-software-updater/wiki/Use-Case-:-Superuser-Access) Access and proceed if access is granted or else will notify an error message
1. The system will download the packages to be updated.
1. The system will install the downloaded updates.
1. The system will notify the user after update process completes

## 1. User closes the window while downloading updates
* The system will prompt to confirm the action
* The application will close if the user confirms.

## 2. User closes the window while installing updates
* The system will prompt a warning
* The application will close if the user confirms.