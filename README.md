# jazz-chrome-ext
Improves the coop jazz tool

## Installation
- Download latest [Release](https://github.com/InteractiveNinja/jazz-chrome-ext/releases)
- Unzip it
- In Google Chrome go to chrome://extensions
- Enable Dev mode (top right corner)
- Choose "load extension" 
- Select the folder of this unzipped folder

## Building from source

### Requirements
- OS: macOS, Linux, or Windows (any platform supported by Node.js 20+)
- Node.js v20.13+ (developed with Node.js v26.13.1)
- npm v10+ (developed with npm v11.20.0)

### Installation of tools
- macOS: `brew install node` or download from https://nodejs.org
- Linux/Debian: `apt install nodejs npm`
- Windows: download installer from https://nodejs.org

### Step-by-step build
1. Clone the repository: `git clone https://github.com/InteractiveNinja/jazz-chrome-ext.git`
2. `cd jazz-chrome-ext`
3. `npm install` (installs devDependencies: parcel, mocha)
4. `npm run build` — bundles `src/main.js` to `dist/main.js` with Parcel
5. `npm run package` — creates `calculate-worktime-firefox.zip` (manifest.json + dist/main.js) for Firefox distribution

### Verifying
- `npm test` — runs the unit tests (note: currently broken due to an ESM/`module.exports` mismatch in src/Time.js and src/IntervalTimer.js, pre-existing issue)
- `npx web-ext lint --source-dir .` — validates the extension for Firefox
