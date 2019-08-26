To publish the vscode-extension to the VS Code store, the following steps are required:
1. [Install the `vsce` package globally](https://code.visualstudio.com/api/working-with-extensions/publishing-extension#installation) (`npm i -g vsce`)
2. Find where npm stores global packages (`npm root -g`)
3. Go to that path and enter the `vsce` folder. In that folder go to the `out` folder and edit the  `npm.js` file
4. Add `--link=true` to the command in line 50 

Before:
```
.then(() => exec('npm list --production --parseable --depth=99999', { cwd, maxBuffer: 5000 * 1024 }))
```
After:
```
.then(() => exec('npm list --production --parseable --depth=99999 --link=true', { cwd, maxBuffer: 5000 * 1024 }))
```
5. Go back to the `jsonforms-tooling` folder and run `npm install`
6. After that, go into the `vscode-extension` folder and run `vsce publish`


***

Follow this instruction to get a `Personal Access Token`
https://code.visualstudio.com/api/working-with-extensions/publishing-extension#get-a-personal-access-token