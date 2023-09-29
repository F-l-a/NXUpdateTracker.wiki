<div align="center">
	<table>
		<tr><td colspan="5" align="center">NXUpdateTracker guide - Quick jump to</td></tr>
		<tr>
			<td><a href="https://github.com/F-l-a/NXUpdateTracker/wiki/Installation-Guide">Installation guide</a></td>
			<td><a href="https://github.com/F-l-a/NXUpdateTracker/wiki/Usage-Guide">Usage guide</a></td>
			<td><a href="https://github.com/F-l-a/NXUpdateTracker/wiki/Building-Guide">Building guide</a></td>
			<td><a href="https://github.com/F-l-a/NXUpdateTracker/wiki">Home</a></td>
			<td><a href="https://github.com/F-l-a/NXUpdateTracker/wiki/Troubleshooting">Troubleshooting</a></td>
		</tr>
	</table>
</div>

# How it works
- HTML part:

  The app is a simple HTML(+JS+CSS) page accessed from the Nintendo Switch's web applet. The HTML page is hosted locally using Mongoose to create a local web server.
  The page consists of a list of Applications contained in some tables. Each app is paired with two version numbers, for the latest available version and for the installed one. The latest version is taken directly from Github's official repository, while the installed one is taken from a JSON file hosted in a GitHub repository. (Each user needs to create his own repository, [here](https://github.com/F-l-a/NXUpdateTracker/blob/main/Guides/README.md)'s a guide on how to create one). The installed version in the JSON can be modified using a button.
  <p align="center">
    <img src="https://raw.githubusercontent.com/F-l-a/NXUpdateTracker/main/Guides/Screenshots/WebApp/Screen-Interfaccia.jpg" alt="App screenshot">
  </p>

- Switch part:
  
  On boot, the app writes the needed files (HTML, JS) in `sdmc:/switch/NXUpdateTracker/`, which will be the server's root folder. The needed files are taken from `romfs:/webapp/` and are hardcoded inside the .nro. To avoid overwriting current files, create an empty  file named `.keep` inside `/switch/NXUpdateTracker/`. (Missing files are copied anyway. The GitHub credentials .ini file -`githubInfo.ini`- is not overwritten if already present).
  <p align="center">
    <img src="https://raw.githubusercontent.com/F-l-a/NXUpdateTracker/main/Guides/logic.png" alt="Logic diagram">
  </p>