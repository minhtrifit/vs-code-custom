# 💎 MINHTRIFIT VISUAL STUDIO CODE CUSTOM DOCUMENTATION 💎

<img src="https://img.shields.io/github/stars/minhtrifit/vs-code-custom"/> ![GitHub code size in bytes](https://img.shields.io/github/languages/code-size/minhtrifit/vs-code-custom)

## 🎨 Theme Extension

![theme](./screenshot/theme.png)

## 📦 Icon Packs Extension

![Icon](./screenshot/icon.png)

## 🛠 Config custom settings

- Step 1: Install fonts in path: **fonts/SF Mono**

- Step 2: Open setting -> font family & update font

![Change-font](./screenshot/change-font.png)

- Step 3: Install extension

![Loader](./screenshot/loader.png)

- Step 4: Open **settings.json** file and add config

```json
{
  "vscode_custom_css.imports": ["file:///C:/Users/ASUS/vscode-ui.css"]
}
```

- Step 5: Copy **vscode-ui.css** file into path in **Step 4** (you can change other path with no problem)

To check you paste correct file yet, just **CTRL + CLICK** path in **Step 4**, if file is open in your VS Code, everything is perfect

- Step 6: Enable **Custom CSS and JS Loader**

Press F1 -> >enable Custom CSS and JS (you will need to restart you VS Code)

![Enable-loader-ex](./screenshot/enable-loader-ex.png)
