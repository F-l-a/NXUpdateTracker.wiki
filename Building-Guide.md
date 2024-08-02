<div align="center">
	<table>
		<tr><td colspan="5" align="center">NXUpdateTracker guide - Quick jump to</td></tr>
		<tr>
			<td><a href="https://github.com/F-l-a/NXUpdateTracker/wiki/Installation-Guide">Installation guide</a></td>
			<td><a href="https://github.com/F-l-a/NXUpdateTracker/wiki/Usage-Guide">Usage guide</a></td>
			<td><a href="https://github.com/F-l-a/NXUpdateTracker/wiki">Home</a></td>
			<td><a href="https://github.com/F-l-a/NXUpdateTracker/wiki/How-it-works">How it works</a></td>
			<td><a href="https://github.com/F-l-a/NXUpdateTracker/wiki/Troubleshooting">Troubleshooting</a></td>
		</tr>
	</table>
</div>

# Building Guide
- STEP 1: Set up the environment. [Here](https://web.archive.org/web/20230606170231/https://blog.teamneptune.net/getting-started-with-nintendo-switch-homebrew-development/)'s a guide. (IMPORTANT: specify the version when creating the environment -> `devkitpro/devkita64:20230622`)
- STEP 2: [Download](https://github.com/F-l-a/NXUpdateTracker/archive/refs/heads/main.zip) this repository inside the docker environment.
- STEP 3: Start the container, go inside the repository folder and run `make`.

This will create a `open_and_copy_to_sd/switch/NXUpdateTracker` folder containing the .nro. All the needed files are automatically generated the first time the app is launched