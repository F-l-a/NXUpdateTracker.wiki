<div align="center">
	<table>
		<tr><td colspan="5" align="center">NXUpdateTracker guide - Quick jump to</td></tr>
		<tr>
			<td><a href="https://github.com/F-l-a/NXUpdateTracker/wiki/Installation-Guide">Installation guide</a></td>
			<td><a href="https://github.com/F-l-a/NXUpdateTracker/wiki">Home</a></td>
			<td><a href="https://github.com/F-l-a/NXUpdateTracker/wiki/Building-Guide">Building guide</a></td>
			<td><a href="https://github.com/F-l-a/NXUpdateTracker/wiki/How-it-works">How it works</a></td>
			<td><a href="https://github.com/F-l-a/NXUpdateTracker/wiki/Troubleshooting">Troubleshooting</a></td>
		</tr>
	</table>
</div>

# Usage Guide
## SWITCH VERSION
- STEP 1: Create a repository and the `Versions.json` file -> Follow [How to create a Github repository](https://github.com/F-l-a/NXUpdateTracker/wiki/%5BUSAGE-GUIDE%5D-How-to-create-a-Github-repository)

- STEP 2: Get a Github API token -> Follow [How to generate a Github API token](https://github.com/F-l-a/NXUpdateTracker/wiki/%5BUSAGE-GUIDE%5D-How-to-generate-a-Github-API-token)

- STEP 3: [Download](https://github.com/F-l-a/NXUpdateTracker/releases/latest) `NXUpdateTracker.zip` from the latest release and extract it (You can skip this step if you already have the latest release).

- STEP 4: Open `/switch/NXUpdateTracker/githubInfo.ini` with a text editor (like Notepad) and insert your repository info and your API token. -> Get these in `STEP 1` and `STEP 2`.

   example `githubInfo.ini` content (this is only an example. use your own info):
  
      API_TOKEN = qwertyuiopasdfghjklzxcvbnm1234567890
      OWNER = F-l-a
      REPO = NXUpdateTracker
      FILE_PATH = Versions.json

- STEP 5: Put the files inside the SD card. Your SD tree needs to be like this:

      SD  (ROOT)
      └──switch  (FOLDER)
         └──NXUpdateTracker  (FOLDER)
            ├──githubInfo.ini  (FILE)
            └──NXUpdateTracker.nro  (FILE)
---
## BROWSER VERSION (Pc / Smartphone / [KFC Ice Cream Machine](https://www.reddit.com/r/memes/comments/p7el6n/there_is_also_someone_who_tweeted_from_a/))
- STEP 1: [Download](https://github.com/F-l-a/NXUpdateTracker/releases/latest) `NXUpdateTracker.html` from the latest release.

- STEP 2: Open `NXUpdateTracker.html` with a text editor (like Notepad) and insert your repository info and your API token. -> Get these in the [SWITCH](https://github.com/F-l-a/NXUpdateTracker/wiki/Usage-Guide/#switch-version) part (`STEP 1` and `STEP 2`).

  <img src="https://raw.githubusercontent.com/F-l-a/NXUpdateTracker/main/Guides/Code/1.png">