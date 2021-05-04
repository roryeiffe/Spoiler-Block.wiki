### Spoiler Block

Spoiler Block is a browser extension that is designed to keep the user's browsing experience spoiler-free or "fresh". In the interest of clarity, a spoiler is any sort of information about a show/movie/book that would reduce tension/surprise for a first-time viewer/reader.

### Anticipated/Potential Features
1. Filter out search results that spoil shows (ex: John dies)
2. Warn users of webpages that may contain spoilers before entering. 
3. Parse data for keywords that would likely appear in a spoiler.

### Completed Features
1. Dictionary of words to block is loaded in from an external JSON file. 
2. Blocks of color are placed over blocks of text with "spoilery" words
3. The user can change the color of the blocks right from the extension pop-up. 
4. The user can adjust the spoiler threshold. The spoiler threshold is a value such that if a webpage has a chance of containing spoilers that is greater than the spoiler threshold, the webpage should be blocked from the user. This functionality isn't implemented yet, but the value is being stored in state.
5. The user can enter their own custom words, as well as create groups to organize their words. These words aren't being blocked yet, but the values are being stored in state. 
6. The toggle switch has been implemented, so users no longer have to deactivate from Chrome whenever they want to turn off the extension.

### Future Features
1. Cross-Platform Functionality: Currently, our platform only works as a Chrome extension, but we hope to extend it to other platforms such as Firefox.
2. Opening up the dictionary to additional franchises, Attack on Titan was the inspiration, but other shows or movies or books besides Star Wars and a general spoiler package is available.