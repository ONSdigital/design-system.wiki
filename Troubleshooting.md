## Error: listen EADDRINUSE: address already in use 0.0.0.0:3030
Sometimes you'll see this because one of the node processes didn't shut down correctly when you stopped the process, or if the build crashed. This usually can be fixed by:

### MacOS
1. Open _Activity Monitor_
2. Highlight process called `node`
3. Click "Force a process to quit" button (Octagon with a cross in it)
4. Select "Force quit"
