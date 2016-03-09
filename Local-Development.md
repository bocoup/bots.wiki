1. Clone repo
2. `npm install`
3. Ensure there is a development token present for the bot you want to work on ([bot list here](https://bocoup.slack.com/apps/manage/A0F7YS25R-bots)). If you have not yet created a staging bot for development, [read this](https://github.com/bocoup/bots/wiki/Creating-a-Bocoup-Bot#working-with-an-existing-bot).
4. If you are developing a bot that needs a connection to our database, run this: `npm run tunnel` (this makes it possible to connect to our staging database from your machine and will open a ssh connection)
5. Open new terminal window.
6. `npm run get-secrets`
7. `npm run start-dev`