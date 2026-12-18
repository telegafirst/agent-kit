# Channel welcome and posts

The owner's bot can speak inside the owner's own channel or group in two ways: greet every newcomer with a message only that newcomer sees, and publish a prepared funnel step as an ordinary post. Both use an existing funnel step as the content; there is no second place to write a text. Read first, change what the owner asked, and read the result back.

## Pick the tool

| The owner wants | Tool |
| --- | --- |
| See which channels are bound, whether the bot reads them, whether a welcome is ready | `get_public_channels`, `get_private_access_channel` |
| Bind or unbind the public channel (open channel with a @handle) | `set_public_channel`, `remove_public_channel` |
| Bind or unbind the private access (closed channel or group) | `set_private_access_channel`, `remove_private_access_channel` |
| Greet every new member with a funnel step | `set_channel_welcome` |
| Publish a funnel step into the channel as a post | `post_channel_step` |
| Change or remove the buttons of a post already in the channel | `edit_channel_post` |

Every change in this reference needs the team right «settings access». If a call is refused for rights, tell the owner which right is missing; do not retry.

## What a newcomer sees

- When a person joins the bound public channel or the bound private chat, the bot sends the chosen step into that chat as a message only the newcomer sees, marked «Видите только Вы». It is sent on every join, a re-join included.
- This works in Telegram only. MAX and VK have no such message: the view says channel_unsupported there.
- The bot must be an administrator of the chat. Telegram does not guarantee delivery to a person who is offline, and the message may disappear after some time. This is Telegram's behaviour: do not promise more.
- If the owner also turned on Telegram's own welcome message (channel profile, Edit, Welcome Message), the newcomer sees both. Say so when you set the welcome.
- Buttons become links: a funnel transition or a goal to a site page, form, product or section opens through the platform link into the bot; a plain address stays a plain address; a mini-app button opens the mini app through a link. Callback buttons do not work in a channel and are dropped.
- A step that is an album (several messages), a GIF, a sticker or a video note is refused: CHANNEL_STEP_UNSUPPORTED. A post into a MAX channel takes a text step only.

## Recipe A: welcome with a mini-app registration button

Use it for «joined the channel, tapped the button, registered in the mini app».

1. Call `get_public_channels` (or `get_private_access_channel`). If the access is not bound, go to recipe C or bind the public channel with `set_public_channel` first. A welcome for an unbound access is saved but not sent: the view shows reason access_not_bound.
2. Choose the content. Call `list_message_chains` and `list_chain_steps` for a step that already fits. Otherwise create a chain with `create_message_chain` and one step with `create_chain_step`: a short greeting in content and no delay. It must be one message, not an album.
3. Make the registration page reachable. For a form, read the page and its mini-app link with `site_list_pages` (mini_app_links); do not invent a startapp link. If there is no form yet, declare it with `site_form_declare` first.
4. Put the button on the step with `update_chain_step`: one goal button (button_target) that opens the page or the form as a mini app (kind web_app), or a deeplink to the site page or the form. Callback buttons and transitions that rely on a tap inside the chat do not work in a channel, so keep to link buttons.
5. Call `set_channel_welcome` with access public or private and step_id set to the number of that step.
6. Verify with `get_public_channels`: the welcome block must show the step and ready true. When ready is false, read the reason: not_set (no step is set), step_inactive (the step is off or deleted: switch it on with `update_chain_step`), access_not_bound (no chat is bound), channel_unsupported (that messenger cannot send it; only Telegram can).
7. Report the step by its number and title, what the newcomer sees, and the limits above. Ask the owner to join the channel from a second account for a live check; do not claim it works from the read-back alone.

To turn the welcome off, call `set_channel_welcome` with step_id null.

## Recipe B: post a step into the channel

1. Read the bound channels with `get_public_channels` or `get_private_access_channel`; confirm the messenger and that the bot reads the channel (ready true).
2. Pick or build the step as in recipe A, steps 2 to 4. The same rule applies: the content and link buttons are posted, callback buttons are not.
3. Call `post_channel_step` with access, channel (telegram or max) and step_id. It publishes at once and the post is visible to everyone in the channel: call it only when the owner asked for exactly this post and after showing the step text.
4. Read the answer and report where it was published. Do not repeat the call to «make sure»: a second call publishes a second post, unless you pass the same request_key both times, which publishes it once.

VK is not supported: a community key cannot publish to the wall. Offer the owner a broadcast or the VK community itself instead.

## Recipe B2: change or remove the buttons of a post that is already out

Use it when the post is published and only its buttons are wrong: a changed link, a button to add, a button to take off. The text and the media of the post are not touched; to change them the owner edits the post in Telegram, or you post a new one with recipe B.

1. Name the post with exactly one of: message_url (the link Telegram copies, https://t.me/<channel>/<id> for an open channel or https://t.me/c/<n>/<id> for a closed one) or channel_message_id (the id `post_channel_step` returned for that post). The bot only edits its own posts in the chat bound for the access: a link to another chat answers CHANNEL_POST_NOT_OURS and nothing is sent.
2. Name the buttons with exactly one of: step_id (a funnel step whose buttons replace the post's, with the same link rules as in recipe A step 4) or `clear_buttons: true` (take every button off). A step with no buttons is refused with CHANNEL_STEP_UNSUPPORTED: use clear_buttons for that, never an empty step.
3. Call `edit_channel_post` with access, channel (telegram only) and the two choices above. Show the owner the new buttons first: the change is visible to everyone at once.
4. Read the answer. `outcome: edited` means the buttons changed; `outcome: unchanged` means the post already showed exactly these buttons, so nothing was sent and a repeat of the call is safe.
5. Refusals: CHANNEL_POST_NOT_FOUND (the post was deleted: offer a new post), CHANNEL_POST_NOT_OURS (the link is another chat's, or the post was not published by this business bot: Telegram does not let a bot edit another author's post), CHANNEL_BOT_LACKS_RIGHT (make the bot an administrator with the right to edit messages), CHANNEL_NOT_SUPPORTED (MAX and VK cannot change buttons alone).

The platform stores nothing about posts, so it cannot list them: take the link or the id from the owner or from the answer of `post_channel_step`.

## Recipe C: bind the private access

1. Ask the owner to add their business bot to the closed channel or group as an administrator. If a call answers CHANNEL_BOT_LACKS_RIGHT, the owner grants the right it names in the messenger.
2. Call `get_private_access_channel` to see what is bound now.
3. Call `set_private_access_channel` with channel (telegram or max) and channel_ref, the numeric id of the chat in that messenger. The platform checks the bot before anything changes; a failed check leaves the previous binding.
4. Read it back with `get_private_access_channel`. To unbind, call `remove_private_access_channel` with channel; the welcome pointer of that access stays but becomes access_not_bound.

## Failure recipes

- CHANNEL_ACCESS_NOT_BOUND: no chat is bound for that access. Bind it (recipe C or `set_public_channel`) and repeat.
- CHANNEL_STEP_NOT_FOUND: the step number is wrong or the step was deleted. Read the numbers with `list_chain_steps`; do not guess.
- CHANNEL_STEP_UNSUPPORTED: the step is an album, a GIF, a sticker, a video note, has nothing sendable, or is a media step posted to MAX. Use one text, photo, video or document message (text for MAX) or pick another step.
- CHANNEL_NOT_SUPPORTED: that messenger cannot do this (a welcome outside Telegram, a post to VK). Choose Telegram or MAX for a post; a welcome is Telegram only.
- CHANNEL_BOT_LACKS_RIGHT: the bot is not an administrator of the chat or lacks a right. Ask the owner to fix it in the messenger, then repeat once.
- CHANNEL_CHAT_RESERVED: that chat is already an operator supergroup of this business or the other access chat. Ask the owner for a separate channel or group.

If a newcomer says they saw nothing, check in this order: the view says ready true; the bot is still an administrator; the person joined within the last minutes (an old join is not greeted); they were online. Delivery to an offline person is not guaranteed and is not a platform fault.

Owners can also set the welcome by hand in the CRM: Settings, Integrations, Channels, the welcome step for each access.
