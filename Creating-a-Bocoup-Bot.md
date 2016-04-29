For every Slack bot, there are two parts.

1. The JavaScript code that serves as the bot's brains.
1. The named Slack bot that serves as the user interface to the bot code.

If you're editing the JavaScript code for an existing bot in order to add functionality to it, you'll need to follow the instructions in [Working on an existing bot](#working-on-an-existing-bot) to create a named Slack bot.

If you're creating a brand new bot, you'll need to follow the instructions in [Creating a brand new bot](#creating-a-brand-new-bot).

## Working on an existing bot

1. Ensure you have executed `npm run get-secrets` to create a `.env` file in the root of the project. This is where the authorization token for your bot will be stored.
1. Visit this URL: <https://bocoup.slack.com/services/new/bot>
2. Enter the desired bot name.
   * For example, if I was working on robocoup, I'd create the bot `robocoup-cowboy`
3. Press the big **Add Bot Integration** button.
4. Copy the bots API token to your clipboard.
5. If you made any changes on this page, click the big **Save Integration** button.
5. Add your development token to `.env` by running `echo TOKEN_ROBOCOUP=YOUR_API_TOKEN >> .env`. When you are done it should look something like this:
```
AWS_ACCESS_KEY_ID=<SECRET KEY HERE>
AWS_SECRET_ACCESS_KEY=<SECRET KEY HERE>
AWS_DEFAULT_REGION=us-east-1
TOKEN_ROBOCOUP=<SECRET KEY HERE>
```

## Creating a brand new bot

Create a folder in `src` for your bot, in this case, `src/samplebot/index.js`

```js
import config from '../../config';
import {createBot} from '../lib/bot';

const samplebot = createBot('samplebot', config.badgebot);

samplebot.on('open', function() {
  console.log(`Connected to ${this.team.name} as @${this.self.name}`);
});

samplebot.on('message', function(message) {
  const channel = this.getChannelGroupOrDMByID(message.channel);
  if (channel.is_im && message.type === 'message' && !message.subtype) {
    channel.send(`You just said: ${message.text}`);
  }
});


export default samplebot;
```

Before merging your new bot into `master`, be sure to follow the steps listed in [Working on an existing bot](#working-on-an-existing-bot) to create a production `samplebot` bot. To ensure it will work in production, ssh to `nest.bocoup.com` and add the production bot token to `/mnt/secrets/bot-keys`.