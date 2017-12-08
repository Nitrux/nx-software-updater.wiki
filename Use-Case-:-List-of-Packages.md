# Use Case : List of Packages

## Data

## Main Scenario
1. Show List of Packages to be updated.
2. Show total Download Size.
3. Functionality to ask user to remind later about the update.

## 1. User closes the window
* The system will set up a future notification to remind user about the updates.
* The application will close and not proceed with the updating process.

## 2. User Clicks on "Remind Later" Button
* The system will set up a future notification to remind user about the updates.
* The application will close and not proceed with the updating process.

## 3. The User Clicks on "Install Now" button
* The system will prompt for [SuperUser](https://github.com/anupam-git/nx-software-updater/wiki/Use-Case-:-Superuser-Access) Access
* The system will proceed for updating the packages if SuperUser access is granted
* The system will notify an error message if SuperUser access is not granted