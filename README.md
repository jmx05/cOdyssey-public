# cOdyssey

A local function-flow visualizer for C, C++, and Python. Choose a function to chart, then hover over a block to preview its source lines or click it to keep those lines in the inspector.

## Download and run

1. Download `cOdyssey-windows-x64.zip` from this repository.
2. Extract the `cOdyssey` folder.
3. Run `cOdyssey.exe` and keep its console window open while using the app. It opens in your default browser. Close the console window to stop it.

This portable package is for 64-bit Windows. You do not need Node.js or Python installed.

## Privacy and Windows security

cOdyssey runs on your computer and listens only on the local loopback address. Source code entered into the app is processed locally, not uploaded to a cOdyssey server.

This demo executable is unsigned. Windows Smart App Control or other security software may warn about or block it. Do not disable Windows security protections just to run this download.

## Scope

cOdyssey creates static flowcharts; it does not run or debug the program. It charts one selected function at a time. It is an early prototype and does not model every C/C++/Python feature or compiler-specific dialect, so treat charts as an aid and check the original source.

The project source code is not included in this repository. For problems with this download, open an issue here.
