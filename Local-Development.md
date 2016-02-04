1. Clone repo
2. `npm install`
3. `npm run tunnel` (this makes it possible to connect to our staging database from your machine and will open a ssh connection)
4. Open new terminal window.
5. Ensure there is a token present for the bot you want to develop ([bot list here](https://bocoup.slack.com/apps/manage/A0F7YS25R-bots)). If you have not yet created a staging bot for development, [read this](https://github.com/bocoup/bots/wiki/Creating-a-Bocoup-Bot#working-with-an-existing-bot).
6. `npm run start-dev`