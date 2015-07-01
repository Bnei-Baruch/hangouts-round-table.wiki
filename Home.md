This page is for operators of the Hangouts Round Table system.

Once your account has been created you are assigned with a "space". The space identifier will appear in all the instructions below. Replace `<space>` with the value you've received. Replace <language> with 2 character language code, e.g. `en` (English), `he` (Hebrew), `es` (Spanish).

# Join links
Join links enable participants and moderators to enter the workshop.
There are several types of join links:

1. Participant joining a free table randomly:
`https://rt.kbb1.com/backend/spaces/<space>/tables/<language>/free`

    *Will create table if no table exists:* **True**

    *Will create table if free table exists:* **False**

    *Example:* Click [https://rt.kbb1.com/backend/spaces/default/tables/en/free](https://rt.kbb1.com/backend/spaces/default/tables/en/free) to join the space `default` with language `en`.

2. Participant joining a fixed table.
`https://rt.kbb1.com/backend/spaces/<space>/tables/<language>/fixed/<sub-space>`

    *Will create table if no table exists:* **True**

    *Will create table if free table exists:* **True**

    *Example:* Click [https://rt.kbb1.com/backend/spaces/sviva-tova/tables/he/fixed/ten-3](https://rt.kbb1.com/backend/spaces/sviva-tova/tables/he/fixed/ten-3) to join a fixed table in the space `sviva-tova` with language `he` and fixed sub-space `ten-3`.

3. Moderator creating a moderated table.
`https://rt.kbb1.com/backend/spaces/<space>/tables/<language>/moderated`

    *Will create table if no table exists:* **True**

    *Will create table if free table exists:* **True**

    *Example:* Click [https://rt.kbb1.com/backend/spaces/mak-online/tables/ru/moderated](https://rt.kbb1.com/backend/spaces/mak-online/tables/ru/moderated) to create a moderated table in the space `mak-online` with Russian language.

4. Participant joining any moderated table.

    *Will create table if no table exists:* **False**

    *Will create table if free table exists:* **False**

    *Example:* Click [https://rt.kbb1.com/#/find-table/arvut/en](https://rt.kbb1.com/#/find-table/arvut/en) to open a page finding a moderated table in the space `arvut` with English language.

5. Participant validating they have enabled Round Table applicaion.
`https://rt.kbb1.com/backend/validate/<language>`

    *Will create table if no table exists:* **False**

    *Will create table if free table exists:* **False**

    *Example:* Click [https://rt.kbb1.com/backend/validate/en](https://rt.kbb1.com/backend/validate/en) to open hangouts with Round Table application validation page.

## How to embed a join button enabled only when the broadcast is present

The `toggleButton()` callback will receive `true` if the instructor has pressed the *Start* button on the instructor page:

```html
<script src="https://rt.kbb1.com/bower_components/webcomponentsjs/webcomponents.js"></script>
<link rel="import" href="https://rt.kbb1.com/join-button-toggler.html">

<script>
    function toggleButton(enabled) {
        console.log(enabled);
    }   
</script>

<join-button-toggler space="default" onToggle="return toggleButton"></join-button-toggler>
```

Update the callback to do what you need e.g. enable or disable a button, change its color etc.

# YouTube player
YouTube player is used to show participants the broadcast with the Focus Group.

Embed YouTube player into your website:

```html
<div id="<player container ID>">Here will appear the focus group broadcast player</div>
<script src="https://rt.kbb1.com/components/onair-player/onair-player.js"></script>
<script>
var videoPlayer;

initOnAirPlayer({
  containerId: '<player container element ID>',
  channelId: '<YouTube channel ID>',
  width: <width in pixels>,
  height: <height in pixels>,
  callback: function (title, player) {
    if (title) {
      // Do something with the live event title and the player
      // For example, save the player object to be able
      // To mute the broadcast when needed
      videoPlayer = player;
    }
  }
});
function mutePlayer() {
  videoPlayer.mute();
}
</script>
```

Note that you can get a direct link of live broadcast on YouTube.com, just click Links button in right bottom of the Hangout window:
![Share YouTube broadcast link](http://i.imgur.com/HqJblTv.png)


# Chat
There is one chat for all the hangouts round tables which everyone can view.
The administration panel for this chat is available from the instructors page.

To embed the chat into your website:
```html
<iframe src="http://chat1.kbb1.com/?label=rt.kbb1.com.<space>&lang=<language>"></iframe>
```