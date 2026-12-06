<p align="center">
  <img src="docs/images/logo.png" width="112" alt="WeightMaxxer icon: a teal scale dial">
</p>

<h1 align="center">WeightMaxxer</h1>

<p align="center"><b>Plan how long it takes to lose or gain weight, what to eat each day, and track your weigh-ins against the plan.</b></p>

<p align="center">
  <a href="https://github.com/TechSavageWorks/weightmaxer/releases/latest"><img src="https://img.shields.io/github/v/release/TechSavageWorks/weightmaxer?label=latest&color=1765c5" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0b1f43" alt="Windows 10 and 11, 64-bit">
  <img src="https://img.shields.io/badge/also-web%20version-0b1f43" alt="Also a web version">
  <img src="https://img.shields.io/badge/install-portable-ff8b17" alt="Portable, no installer">
</p>

<p align="center">
  <a href="#download">Download</a> · <a href="#getting-started">Get started</a> · <a href="#features">Features</a> · <a href="#screenshots">Screenshots</a> · <a href="#updates-and-settings">Updates</a> · <a href="#development">Development</a>
</p>

<p align="center">
  <img src="docs/images/hero.png" width="900" alt="WeightMaxxer plan view: a forecast updated from the latest weigh-in, with daily calorie targets and a weight chart">
</p>

## Features

WeightMaxxer is a small Windows app, also available as a [web version](https://weightmaxer.techsavage3d.com/), for anyone planning a weight change. Enter your sex, age, height, weight, goal and activity level, and it works out a realistic timeline and daily calories, then helps you stay on track.

<table>
  <tr>
    <td width="33%" valign="top"><h3>🎯 Plan</h3>Lose or gain weight by weekly pace or by a target date, with a realistic goal date.</td>
    <td width="33%" valign="top"><h3>🍽️ Daily calories</h3>Calorie targets that adjust after each weigh-in, never below a safe minimum.</td>
    <td width="33%" valign="top"><h3>🥗 Macros</h3>Daily protein, fat and carbohydrate in grams for three eating styles, plus fibre.</td>
  </tr>
  <tr>
    <td valign="top"><h3>⚖️ Weigh-ins</h3>Log your weight and see an updated forecast against your original plan.</td>
    <td valign="top"><h3>📈 Charts</h3>By week or by date; point at any spot to read the plan and your weigh-in.</td>
    <td valign="top"><h3>🔒 Private</h3>Your data stays on your device. The only network request is the update check.</td>
  </tr>
</table>

### Planning

- **Lose or gain weight:** set a goal below or above your starting weight. Plan by weekly pace or by a target date.
- **Daily calories that adjust:** each weigh-in recalculates the remaining calorie schedule, macros and estimated completion from your latest recorded weight.
- **Your own calorie minimum:** plans never go below 1,200 kcal (women) or 1,500 kcal (men) unless you set a lower minimum, down to 800 kcal, which shows a warning to get medical advice.
- **Macro targets:** daily protein, fat and carbohydrate in grams for Balanced, Lower carb or Lower fat eating, plus a fibre target.
- **Safety warnings:** WeightMaxxer flags paces faster than 1% of body weight per week, and goals in the underweight or obese range.

### Tracking and display

- **Weigh-in log:** record your weight and see an updated forecast, with progress compared against your original plan. Correcting, deleting or importing entries updates the forecast too.
- **Weeks or dates:** show the charts by week number or by calendar date.
- **Read any point:** point at a chart to see the date, the planned weight and any weigh-in there.
- **Light and dark mode:** follow your device, or pick light or dark.
- **Private:** your data stays on your device. The Windows app's only network request is the update check to GitHub; the web version sends nothing anywhere after the page loads.

The numbers are estimates (Mifflin–St Jeor and about 3,500 kcal per pound), not medical advice.

## Screenshots

<table>
  <tr>
    <td width="50%" align="center"><b>Track weigh-ins against your plan, and point at the chart for any date</b><br><img src="docs/images/weigh-ins.png" alt="Weigh-ins view with nine entries plotted against the planned weight line"></td>
    <td width="50%" align="center"><b>Plan a weight gain, with daily macros</b><br><img src="docs/images/gain-and-macros.png" alt="A plan to gain 15 lb with a daily surplus, weight chart, BMI scale and protein, fat and carb targets"></td>
  </tr>
  <tr>
    <td align="center"><b>Updates show what's new and wait for you</b><br><img src="docs/images/update-banner.png" alt="Update banner offering WeightMaxxer 1.3.0 with What's new bullets and Download and Later buttons"></td>
    <td></td>
  </tr>
</table>

## Download

<p>
  <a href="https://github.com/TechSavageWorks/weightmaxer/releases/latest"><b>⬇️ Get the latest release</b></a> · <a href="https://github.com/TechSavageWorks/weightmaxer/releases">All releases</a> · <a href="https://weightmaxer.techsavage3d.com/">Open the web version</a>
</p>

| File | What it is |
| --- | --- |
| `WeightMaxxer-win-x64.zip` | The app: `WeightMaxxer.exe`, a short `README.txt` and third-party notices. |
| `Weightmaxer-win-x64.zip` | The same app under the original package name, for existing automatic updaters. Existing updates keep your executable filename and shortcuts. |
| `SHA256SUMS.txt` | SHA-256 checksums to check the zips against. |

**No install needed:** the [web version](https://weightmaxer.techsavage3d.com/) has the same planner, macros and weigh-in log in any modern browser, on phones as well as computers. It saves your data in that browser only; use **Settings › Export data** to keep a copy or move it to another device.

## Requirements

- 64-bit Windows 10 or Windows 11 (x64). Windows on ARM and 32-bit Windows aren't supported.
- Microsoft Edge WebView2 Runtime, which is included with current Windows. If it's missing, WeightMaxxer tells you where to get it.
- No administrator rights and no installer.
- The web version needs a current Chrome, Edge, Firefox or Safari with site storage allowed.

Automated tests run on GitHub's Windows Server machines. Testing by hand on Windows 10 and 11 desktops is still to be done; please open an issue if something doesn't work.

## Getting started

1. Download `WeightMaxxer-win-x64.zip` from the [latest release](https://github.com/TechSavageWorks/weightmaxer/releases/latest).
2. Right-click the zip, choose **Extract All**, and pick a folder you own, such as `Documents\WeightMaxxer`. Avoid `Program Files`, because WeightMaxxer can't update itself there.
3. Double-click `WeightMaxxer.exe`. WeightMaxxer isn't code-signed yet, so the first time Windows SmartScreen may show **Windows protected your PC**. Choose **More info**, then **Run anyway**.
4. Fill in **About you** and your goal; the plan, calories and chart appear as you type.
5. Optional: right-click `WeightMaxxer.exe` and choose **Pin to Start** or **Send to › Desktop (create shortcut)**. Updates keep the same file, so shortcuts keep working.

## How to use

- **Plan:** fill in **About you** with your sex, age, height, starting weight, goal weight and activity level. Choose **lb / ft** or **kg / cm** at the top of the form.
- **Pace or date:** **Plan by › Pace** sets how much to lose or gain each week. **Target date** works out the pace from a date instead.
- **Lowest daily calories:** optional. Leave it empty for the standard minimum, or enter 800 kcal or more. Values below the standard minimum show a warning; eat that little only with a doctor's supervision.
- **Results:** your goal date, what to eat now, maintenance calories and your daily deficit or surplus. Below them are the weight chart, your BMI, **Daily macros** (pick a diet style in the card) and the week-by-week **Calorie schedule**.
- **Weigh-ins:** open **Weigh-ins**, pick a date, enter your weight and press **Add weigh-in**. A second entry for the same date replaces the first. **History** lists entries with the change since the previous one; **Delete** removes one.
- **Charts:** point at a chart (or touch and drag on a phone) to see the date and the planned weight; on the **Weigh-ins** chart it also shows a weigh-in within 3 days. **Weeks / Dates** above each chart switches the time axis for both charts.
- **Appearance:** the sun or moon button at the top right switches between light and dark. **Settings › Appearance** also offers **System**, which follows your device.
- **Saving:** everything saves automatically as you type. Nothing is uploaded.

After clicking a chart:

| Keys | What they do |
| --- | --- |
| ← / → | Move the readout a week at a time |
| Shift+← / Shift+→ | Move the readout a day at a time |
| Home / End | Jump to the start / end of the chart |
| Esc | Close the readout |

<details>
<summary><b>How weigh-ins update the forecast</b></summary>

The latest weigh-in dated from your plan start through today updates the remaining schedule, calories, macros, BMI and estimated goal date immediately. Your original starting weight/date and chosen goal stay saved. **Pace** keeps your weekly pace; **Target date** keeps the deadline and recalculates the required pace, subject to your calorie minimum. Once you reach or pass your goal, the schedule shows maintenance instead of reversing direction. Entries before the plan start or after today stay in History without changing the forecast. The chart shows recorded history followed by the updated forecast, while ahead/behind compares with the original plan.
</details>

<details>
<summary><b>Using the web version</b></summary>

Your data is kept in the browser you use, on that device. Private or incognito windows forget it when closed, and clearing site data erases it. **Settings › Export data** saves a `.json` file, and **Import data** loads one, including into another browser or device. The web version has no update banner; it's always the latest version when you open it.
</details>

## Updates and settings

WeightMaxxer checks [this repository's releases](https://github.com/TechSavageWorks/weightmaxer/releases) for a newer version when it starts, every five minutes while its window is open and not minimized, and when you come back to the window if at least two minutes have passed since the last check. **Settings › Updates** has **Check now** (at most once a minute) and shows when the last successful check was.

When a new version is available, a banner shows both version numbers and a short **What's new** list, with **Read more** when the release notes have more. Nothing downloads or installs until you choose:

1. **Download** fetches the zip from GitHub over HTTPS. It checks the file against the release's SHA-256 checksum and confirms it contains a 64-bit WeightMaxxer program of exactly that version.
2. **Install and restart** closes WeightMaxxer, keeps a backup of the current version, replaces `WeightMaxxer.exe` (whatever you renamed it to) and starts the new version. If the new version doesn't open its window, the backup is put back and the old version starts again with an explanation. Finish any weigh-in you're typing first; WeightMaxxer reminds you.

<details>
<summary><b>Checks, limits and checksums</b></summary>

Checks are cached, so an unchanged answer costs GitHub almost nothing. WeightMaxxer also follows GitHub's limit of 60 checks an hour per network, waiting automatically when GitHub asks it to. If a check fails, **Settings › Updates** says so and shows when the last successful check was. It never claims you're up to date after a failed check.

A matching checksum shows the file is the one published in this repository's release. It isn't a code-signing signature.
</details>

| What | Where |
| --- | --- |
| Your plan, weigh-ins and choices | `%APPDATA%\Weightmaxer\data.json` (plus `data.json.bak`, the previous save) |
| Update downloads, the backup of the previous version, logs, and the window's browser data | `%LOCALAPPDATA%\Weightmaxer\` |
| Web version data | The browser's local storage for `weightmaxer.techsavage3d.com` |

Updating never touches your data. Release history is in [`docs/releases/`](docs/releases/).

If you used the web version at its earlier address (`techsavage1989.github.io/weightmaxer`), your data stayed with that address: export it there and import it here. The web version is redeployed automatically whenever a change reaches `main` and all checks pass.

## Troubleshooting

- **"WeightMaxxer needs the Microsoft Edge WebView2 Runtime":** install the Evergreen runtime from [Microsoft](https://developer.microsoft.com/microsoft-edge/webview2/) and start WeightMaxxer again.
- **"WeightMaxxer can't update itself in …":** the folder is read-only for your account (for example `Program Files`). Move `WeightMaxxer.exe` to a folder such as `Documents` and start it from there, or download the new version yourself.
- **"Couldn't check for updates":** check your internet connection. On a shared network GitHub may limit checks for a while; WeightMaxxer waits and tries again.
- **An update didn't finish:** WeightMaxxer restores the previous version automatically and says why. A copy of the previous version is in `%LOCALAPPDATA%\Weightmaxer\backup\`. Logs are in `%LOCALAPPDATA%\Weightmaxer\logs\`.
- **Starting fresh:** close WeightMaxxer and delete `%APPDATA%\Weightmaxer\data.json`. This erases your plan and weigh-ins.

## Development

Read [AGENTS.md](AGENTS.md) and [DEVELOPMENT_HANDOFF.md](DEVELOPMENT_HANDOFF.md) first, then the shared [repository standards](docs/REPOSITORY_STANDARDS.md). The updater design is described in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

WeightMaxxer is written in Go with a WebView2 window ([go-webview2](https://github.com/jchv/go-webview2)). It cross-compiles from Linux, macOS or Windows without a C compiler. You need Go (version in `go.mod`), Python 3, and Node.js 22 for the browser tests.

```bash
python3 scripts/build.py
```

That builds `dist/WeightMaxxer.exe`, the primary `dist/WeightMaxxer-win-x64.zip`, the compatible `dist/Weightmaxer-win-x64.zip` and `dist/SHA256SUMS.txt`. The two executable names contain identical builds; the existing updater continues to request its original package name.

```bash
go test ./...
python3 -m unittest discover -s scripts -p "test_*.py" -v
npm ci --prefix tests && npm test --prefix tests
```

On Windows, the end-to-end update test installs an old build, updates it from a local HTTPS feed, and covers a tampered download and a rollback:

```bash
go test ./tests/e2e -v -timeout 25m
```

The website is built from the same `web/` files:

```bash
python3 scripts/build_site.py
```

That writes `site/index.html` and `site/icon.png`. Serve the folder with any static web server, for example `python3 -m http.server --directory site`.

GitHub Actions runs all of these on every push. A merge to `main` redeploys the website, and a new `VERSION` also publishes that version's Windows release.
