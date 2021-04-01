First, clone the repository:
```
git clone https://github.com/roryeiffe/Spoiler-Block
cd Spoiler-Block
```
Run the following npm commands:
```
npm install
npm run build
```
- Next, go to chrome://extensions/. 
- Enable developer mode on the top right of the webpage. 
- Click Load unpacked on the top left of the webpage.
- Navigate to the repostory directory, and load the build folder. 
- Optional: pin the extension for quicker access by clicking on the extension icon on the top right of chrome and finding "Spoiler Block". 
- Test it out by clicking on the Spoiler Block extension. A pop-up should appear.

To test:
```
npm start
```
And go to browser. The contents of the extension can be accessed by going to localhost:3000. When you are ready to test it out in the pop-up window, run
```
npm run build
```