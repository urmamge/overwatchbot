# Privacy Policy

Last updated: 22 December 2026

This policy explains what information Overwatch Bot ("the bot") uses and what happens to it. The bot is run by urmamge Productions (Matthew Hearst). If you have a question, email contact@matthewhearst.com.

The latest version of this policy is at https://matthewhearst.com/bots/overwatchbot/privacy-policy/

## What the bot collects

**When you use a command or press a button.** Discord sends the bot your account details (like your user ID and username), the ID of the server and channel you used it in, and what you picked or typed. That includes half-typed hero, map and rank names, so it can suggest the rest. Apart from the next two things, the bot uses this only to send you a reply.

**Multi-page replies.** When a reply has page buttons, the bot keeps your user ID and the reply's ID in memory for 15 minutes, so only you can turn the pages. After 15 minutes, or when the bot restarts, they're gone. They're never written to disk.

**Waiting between commands.** The bot also keeps your user ID in memory for 3 seconds after you run a command, so nobody can run lots of them at once.

**/autopost.** When someone with the Manage Server permission turns on /autopost, the bot saves the server's ID, the channel's ID, and the ID of the role to ping (if one was picked). It needs these to post new patch notes in the right place. They're kept until:

- someone runs `/autopost off`,
- the bot is removed from the server, or
- the channel is deleted or the bot can no longer see it.

If the file they're saved in ever gets damaged, they stay in it until it's been fixed.

**Error logs.** If something goes wrong, details of the error are written to the bot's log so it can be fixed. These can include a server, channel or role ID, or what was picked or typed in a command. They're only used for fixing problems.

## What the bot doesn't collect

- It can't read your messages. It only asks Discord for what it needs to see slash commands, not message content.
- It doesn't save your username, profile, messages, IP address or anything else about you.
- It doesn't use analytics, tracking or ads.

## Who it's shared with

Nobody. Nothing that says who you are is ever sold, rented or shared.

The bot runs on Discord, so everything you do with it also goes through Discord. Discord's own privacy policy covers that: https://discord.com/privacy

The bot downloads patch notes and hero stats from Blizzard's website. For `/stats` it asks for the input, region, mode, map and rank you picked, but it doesn't tell Blizzard who's asking.

## Your choices

- Run `/autopost off` to delete your server's /autopost settings.
- Remove the bot from your server, or from your account under User Settings > Authorized Apps, to stop it getting any information about you.
- Email contact@matthewhearst.com to ask what the bot has stored about you or your server, or to ask for it to be deleted.

## Age

You need to be old enough to use Discord to use the bot. That's at least 13, or older in some countries.

## Changes to this policy

If this policy changes, the new version will be posted at the link above with a new "Last updated" date.
