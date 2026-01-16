# Zed bug report

This repo contains code to reproduce an error for the Zed code editor.

## Bug details

When debugging a typescript project ran using `tsx watch`, the debugger incorrectly stops/crashes when a file changes.

The expected behavior would be for the debugger to automatically restart with the updated process as target to debug.

## How to reproduce
1. Start the Zed debugger for the `Server` debug preset (`.zed/debug.json`)
2. Make a change to the `index.ts` file
3. The debugger stops running

## Output
- When starting the debugger (this works just fine initially):
```
Debugger attached.

> test@1.0.0 start
> tsx --watch ./index.ts

Debugger attached.
Debugger attached.
```
- After updating `index.ts` (this is the last output, the debugger needs to be manually restarted after this):
```
Restarting './index.ts'
```

## Extra info
`tsx` is a tool to easily run typescript code. Using the `watch` option, it allows to automatically restart the project when file changes are made. This makes it easy for the developer as they do not have to manually restart the project every time an edit was made.
