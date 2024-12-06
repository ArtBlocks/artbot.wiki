# Artbot onboarding for Art Blocks Engine partners / Artists
## What can Artbot do for me?
Things you can use Artbot for:
- Reporting sales/lists to channels in your Discord server
- Reporting new mints to a channel in your Discord server
  - Currently this only works for engine partners - not set up for artist servers (yet)
- ~~Reporting new mints on Twitter via a Twitter bot (a la [@artbotartbot](https://twitter.com/artbotartbot?lang=en))~~
  - Recent changes to Twitter's API has broken this functionality for now


Things artists/partners can't use Artbot for (yet!):
- `#?` commands

## How to set up Artbot in your Discord server
First things first, have the Discord server owner use the following link to add Artbot to your server: https://discord.com/oauth2/authorize?client_id=794646394420854824&permissions=84992&scope=bot

Assuming that went well, Artbot should be in your server, but has no knowledge of any channels. Make sure it has permission to post in any channels you want it to post in (e.g. #sales-feed, #listing-feed, #new-mints, etc)

### Getting the channel IDs
For each channel you want Artbot to post in, you need to get the channel ID

First, right click on the channel name, and copy the link

<img width="309" alt="Screenshot 2023-05-10 at 9 40 47 AM" src="https://github.com/ArtBlocks/artbot/assets/18132641/05bdc605-c524-4bbf-9cf2-7d74b204aef2">

Then, paste the link somewhere and copy the last section of the url - that is the channel ID!
![image](https://github.com/ArtBlocks/artbot/assets/18132641/a8c16244-6503-4a27-91e5-fd3fe45873a6)

After you have completed the above steps, reach out to Grant (grant#6616 on Discord) with a list of channel IDs and functionality requests to help you set up the rest!

<!--## Twitter Bot instructions - DEPRECATED

**TWITTER FUNCTIONALITY IS BROKEN! DISREGARD BELOW (I'm keeping it in case I need it again in the future)**

If you want to have a Twitter Bot that posts your mints, you will need to do a few extra setup steps:
1. Make the twitter account for the bot (note: you will need to provide a email and phone number to proceed)

   a. In the new account, go to Settings > Your account > Account information > Automation > Set up account automation > add your project's twitter account to get the automated tag
<img width="225" alt="Screenshot 2023-02-09 at 2 18 02 PM" src="https://user-images.githubusercontent.com/18132641/217927594-51224e6d-b70d-4008-ba8a-d4f22a43402d.png">

2. Go to [the Twitter Developer portal](https://developer.twitter.com/en/portal/dashboard) and sign up for a developer account USING THE BOT TWITTER ACCOUNT
3. Create a new project, and add an app

4a. Go into the User Authentication set up and make sure you have the following settings set
<img width="300" alt="Screenshot 2023-07-18 at 9 52 40 AM" src="https://github.com/ArtBlocks/artbot/assets/18132641/7a7aab87-f58d-47fb-beaa-3c1adb00cb50">

4b. Set the Callback URL and Website URL to your platform's site (these fields are required, but aren't used as far as I can tell)

5. Save the API Key and Secret in a secure location
6. Click on "Keys and tokens" tab at the top
7. Generate an "Access Token and Secret" for the bot account
8. Save the access token and secret in a secure location
9. Reach out to Grant to complete the process!-->


**OR** if you are feeling extra plucky, you can open the Artbot PR yourself!

Examples:

Owen Moore adding a sales channel to his server: https://github.com/ArtBlocks/artbot/pull/468

