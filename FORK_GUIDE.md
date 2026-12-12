# Guide for creating and maintaining an edit of JumpHUD

## Pre-requisites

- GitHub account
- git https://git-scm.com/install/
- VSCode (VSCodium) https://github.com/VSCodium/vscodium/releases/latest
- (Recommended) VSCode VDF Extension https://github.com/cooolbros/vscode-vdf

## Forking

1. Go to https://github.com/itsmmarc/jumphud
2. Create a new fork using the button at the top right of the page.
    - Untick the checkbox that says "Copy the `master` branch only"

<img width="940" height="165" alt="image" src="https://github.com/user-attachments/assets/21c7ac13-9e1c-43b6-a1a0-243fb77cff5a" />
<img width="940" height="648" alt="image" src="https://github.com/user-attachments/assets/3b175b9f-2cf4-43c0-bc40-b8f228eb5211" />

3. Clone your fork
    - Open `tf/custom` in VSCodium
    - Open the console using `ctrl + ~`
    - enter `git clone https://github.com/YOUR_GITHUB_USERNAME/jumphud.git`
    - enter `cd jumphud`


*If you are starting with a new edit, skip steps 4-6. Make your changes before proceeding with step 7.*

4. Checkout the version of jumphud that your edit currently uses.
    - enter `git checkout VERSION_NUMBER`, eg: `git checkout v2.5.1`. You can see a full list of tags [here](https://github.com/itsmmarc/jumphud/tags)
5. Create a new branch, this will be where your edit lives
    - enter `git checkout -b YOUR_EDIT`
6. Drag and drop your existing edit into the `jumphud` folder you created with step 3 in `tf/custom`
7. Commit the changes that your edit made
    - enter `git commit -a -m "MESSAGE"`
    - enter `git config set push.autoSetupRemote true`
    - enter `git config user.name "YOUR_GITHUB_USERNAME"`
    - enter `git config credential.username "YOUR_GITHUB_USERNAME"`
    - follow the prompts to login to github
    - enter `git push` to sync your local changes with github

## Updating

1. Go to `https://github.com/YOUR_GITHUB_USERNAME/jumphud/tree/YOUR_EDIT`

2. Click "Sync fork" then "Update branch"

<img width="940" height="441" alt="image" src="https://github.com/user-attachments/assets/59817164-5355-43ed-bf4b-135fb50d836b" />

3. Handle any merge conflicts if there are any.

4. Open your local `jumphud` folder and enter `git pull` in console.

5. You are up to date with the latest version!
