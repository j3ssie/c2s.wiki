## Token part
```
;bunch of token
[configs]
sender_token = xoxb-xxx
user_token = xoxp-xxx
local_name = "Mac-01"
node_id = "MM-001"
```

_**sender_token**_ is the token that your bot gonna use to send message to some channel in the channel config part. This could be token of the user or [an app](https://api.slack.com/apps). 

**_user_token_** is [**user token**](https://get.slack.help/hc/en-us/articles/215770388-Create-and-regenerate-API-tokens) that used to search through some of channel below. So make sure this user have **permission** in some channel in the channel config part.

_**local_name**_ is the footer of status message(currently just information).

_**_node_id_**_ is unique name of the bot run this tool(currently just information).