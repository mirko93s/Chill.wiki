**Requirements**  
`node.js 14.15.1 LTS`
> [Get node.js here](https://nodejs.org/dist/latest-v14.x/)

**Dependencies:**  
`npm install`
> It should automatically install all the required dependencies.
> If not you need to manually install all the dependencies listed in the package.json file.
> Doing `npm install <dependency-name>`.

**Api keys:**  
`config.json`
> Get and set all your token/api keys to run the bot properly.

**Post-Install**
> Post-Install section is outdated, there are many new things you should set if you are planning to self-host the bot.

(Set these commands or just delete the files if you don't need them)  
`./commands/Bot/`  

> Set the link in the `website` file. ***(delete the file if you don't have a website)***  
> Set the link in the `invite` file. ***(delete the file if you don't need to share the bot's invite)***  
> Set the link in the `project` file. ***(delete the file if you don't have a github page)***  
> Set the guild and channel IDs in the `bugreport` file. ***(delete the file if you don't need to receive bug reports)***  

`./commands/Owner/`  
> Set your ID in the `botactivity` file.  

`./chill.js`  
> Set channels IDs at line 69-70 and 74-75. ***(Delete those lines if you don't need counters in your server)***
*client.channels.cache.get(\`paste-id-here\`)*