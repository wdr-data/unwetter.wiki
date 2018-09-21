## Twitter Feed
In case of an weather alert, public News Broadcaster are forced to provide the alert information to the public. One way is to distribute the information via tweet.

Our Service suggests an automated generated text example for a tweet.

*Example*:
"
Amtliche #Unwetterwarnung des Deutschen Wetterdienstes für ganz Westfalen und der Großteil des Rheinlandes. Sturmböen möglich. Gültig Morgen, von 06:00 Uhr bis 18:00 Uhr. @DWD_presse
"

The limit for a tweet are 280 characters. Thus, we generate a couple of tweet-options. The first which fit the character limit is then suggested to the user. 

The text is generated based on the following rule-set:  
```
'{prefix} amtliche #Unwetterwarnung des Deutschen Wetterdienstes für '  
'{areas}. {text} möglich. Gültig {dates}. @DWD_presse',
'{prefix} amtliche Unwetterwarnung des Deutschen Wetterdienstes für '  
'{areas}. {text} möglich. Gültig {dates}.',
'{prefix} amtliche #Unwetterwarnung des Deutschen Wetterdienstes für '  
'{regions}. {text} möglich. Gültig {dates}. @DWD_presse',
'{prefix} amtliche Unwetterwarnung des Deutschen Wetterdienstes für '  
'{regions}. {text} möglich. Gültig {dates}.'  
```


`prefix` = 'Aktualisierte', if `event.msg_type == update`  
`areas` = based on [RegionAlgorithm](https://github.com/wdr-data/unwetter/wiki/RegionAlgorithm)  
`text` = based on `event.event`  
`dates` = based on `event.onset` and `event.expires`  