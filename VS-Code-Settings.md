## for java
1. launch configure
```json
{
  // Use IntelliSense to learn about possible attributes.
  // Hover to view descriptions of existing attributes.
  // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
  "version": "0.2.0",
  "configurations": [
    {
      "type": "java",
      "name": "Debug (Launch) with Arguments Prompt",
      "request": "launch",
      "mainClass": "",
      "args": "--spring.profiles.active=home_local_dev"
    },
    {
      "type": "java",
      "name": "Debug (Launch) - Current File",
      "request": "launch",
      "args": "--spring.profiles.active=home_local_dev",
      "env": {
        "EUREKA_URL": "http://127.0.0.1:7990/eureka/",
        "HOST_IP": "127.0.0.1"
      },
      "mainClass": "${file}"
    },
    {
      "type": "java",
      "name": "Debug (Launch)-APIsApplication<apis-service>",
      "request": "launch",
      "args": "--spring.profiles.active=home_local_dev",
      "env": {
        "EUREKA_URL": "http://127.0.0.1:7990/eureka/",
        "HOST_IP": "127.0.0.1"
      },
      "mainClass": "com.xzlcorp.apis.APIsApplication",
      "projectName": "apis-service"
    }
  ]
}

```

```json
{
// Use IntelliSense to find out which attributes exist for C# debugging
// Use hover for the description of the existing attributes
// For further information visit https://github.com/OmniSharp/omnisharp-vscode/blob/master/debugger-launchjson.md
"version": "0.2.0",
"configurations": [
        {
            "name": ".NET Core Launch (web)",
            "type": "coreclr",
            "request": "launch",
            "preLaunchTask": "build",
            // If you have changed target frameworks, make sure to update the program path.
            "program": "${workspaceFolder}/bin/Debug/netcoreapp2.0/vscode-env.dll",
            "args": [],
            "cwd": "${workspaceFolder}",
            "stopAtEntry": false,
            "internalConsoleOptions": "openOnSessionStart",
            "launchBrowser": {
                "enabled": true,
                "args": "${auto-detect-url}",
                "windows": {
                    "command": "cmd.exe",
                    "args": "/C start ${auto-detect-url}"
                },
                "osx": {
                    "command": "open"
                },
                "linux": {
                    "command": "xdg-open"
                }
            },
            "env": {
                "ASPNETCORE_ENVIRONMENT": "Development"
            },
            "sourceFileMap": {
                "/Views": "${workspaceFolder}/Views"
            }
        },
        {
            "name": ".NET Core Attach",
            "type": "coreclr",
            "request": "attach",
            "processId": "${command:pickProcess}"
        }
    ]
}
```






2. settings configure
```json
{
  //保存时对代码进行格式化
  "editor.formatOnType": true,
  "editor.formatOnSave": true,
  "editor.fontSize": 18,
  "window.zoomLevel": 0,
  "explorer.confirmDelete": false,
  "explorer.confirmDragAndDrop": false,
  "eslint.alwaysShowStatus": true,
  "eslint.run": "onSave",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "editor.suggestSelection": "first",
  "vsintellicode.modify.editor.suggestSelection": "automaticallyOverrodeDefaultValue",
  "[javascript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "editor.formatOnPaste": true,
  "files.exclude": {
    "**/.classpath": true,
    "**/.project": true,
    "**/.settings": true,
    "**/.factorypath": true
  },
  "java.project.importOnFirstTimeStartup": "automatic",
  "java.jdt.ls.vmargs": "-XX:+UseParallelGC -XX:GCTimeRatio=4 -XX:AdaptiveSizePolicyWeight=90 -Dsun.zip.disableMemoryMapping=true -Xmx1G -Xms100m -javaagent:\"/Users/code/.vscode/extensions/gabrielbb.vscode-lombok-1.0.1/server/lombok.jar\"",
  "[java]": {
    "editor.suggest.snippetsPreventQuickSuggestions": true,
    "editor.defaultFormatter": "redhat.java"
  },
  "java.home": "/Library/Java/JavaVirtualMachines/jdk-11.0.6.jdk/Contents/Home",
  "gradle.debug": true,
  "gradle.disableConfirmations": true,
  "gradle.nestedProjects": true,
  "java.codeGeneration.generateComments": true,
  "java.codeGeneration.hashCodeEquals.useJava7Objects": true,
  "beautify.options": {},
  "gradle.javaDebug": {
    "tasks": ["run", "runBoot", "test", "intTest", "integration"]
  },
  "java.codeGeneration.toString.skipNullValues": true,
  "java.codeGeneration.useBlocks": true,
  "java.maven.downloadSources": true,
  "java.format.settings.profile": "GoogleStyle",
  "java.format.settings.url": "https://raw.githubusercontent.com/google/styleguide/gh-pages/eclipse-java-google-style.xml",
  "boot-java.change-detection.on": true,
  "java.configuration.updateBuildConfiguration": "automatic",
  "java.debug.logLevel": "info",
  "java.dependency.packagePresentation": "hierarchical",
  "workbench.iconTheme": "material-icon-theme",
  "material-icon-theme.activeIconPack": "react",
  "material-icon-theme.opacity": 0.6,
  "boot-java.live-information.automatic-tracking.on": true,
  "go.formatTool": "gofmt",
  "editor.fontLigatures": false
}

```


## for golang


