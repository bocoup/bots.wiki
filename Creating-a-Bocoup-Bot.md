For every Slack bot, there are two parts.

1. The JavaScript code that serves as the bot's brains.
1. The named Slack bot that serves as the user interface to the bot code.

If you're editing the JavaScript code for an existing bot in order to add functionality to it, you'll need to follow the instructions in [Working on an existing bot](#working-on-an-existing-bot) to create a named Slack bot.

If you're creating a brand new bot, you'll need to follow the instructions in [Creating a brand new bot](#creating-a-brand-new-bot).

## Working with an existing bot

1. Visit this URL: <https://bocoup.slack.com/services/new/bot>
1. Enter the desired bot name.
   * For example, if I was working on robocoup, I'd name the bot `robocoup-cowboy`
1. Press the big **Add Bot Integration** button.
1. Note the bot's API Token, and create a `TOKEN_????????` file in the project root containing that API Token.
   * For example, for robocoup, I might do: `echo YOUR_API_TOKEN > TOKEN_ROBOCOUP` 
1. If you made any changes on this page, click the big **Save Integration** button.


## Creating a brand new bot

This example `src/samplebot/index.js` file looks for a `TOKEN_SAMPLEBOT` API Token file in the project root, and if not found, falls back to the `config.creds.slack.samplebot` property in `bots.json`:

```js
import Slack from 'slack-client';
import config from '../../config';
import {get as getToken} from '../lib/token';
const key = getToken(config, 'samplebot');

const samplebot = new Slack(key, true, true);

samplebot.on('open', function() {
  console.log(`Connected to ${this.team.name} as @${this.self.name}`);
});

samplebot.on('message', function(message) {
  const channel = this.getChannelGroupOrDMByID(message.channel);
  if (!channel.is_im && message.type === 'message' && !message.subtype) {
    channel.send(`You just said: ${message.text}`);
  }
});
```

Before merging your new bot into `master`, be sure to follow the steps listed in [Working on an existing bot](#working-on-an-existing-bot) to create a production `samplebot` bot. Be sure to add the bot's API key to `bots.json` and `scp` it over to `/mnt/secrets` on `nest.bocoup.com`, using the robocoup entry as an example.