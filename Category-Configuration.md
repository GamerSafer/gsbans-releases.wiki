This is an advanced section that allows servers to configure the configuration present on the plugin.
This is done by configuring a `configuration.json` present in the plugin.

## Step 1: Generating the file
This is currently stored internally in the plugin, so to get the currently present configuration type the following command in console `/gsbdumpcategories`.
<img width="873" alt="Screenshot 2024-09-21 at 10 48 59 PM" src="https://github.com/user-attachments/assets/5fa49ced-50c9-41d6-9147-fafc4e6cd095">

After doing this a new file will be created in the `GSBans` directory.
<img width="868" alt="Screenshot 2024-09-21 at 10 49 19 PM" src="https://github.com/user-attachments/assets/83bb047c-9554-432f-a583-d9e1746fb37c">

You can now open this file to open the configuration.

## Step 2: Editing this Configuration
The file is formated as a json object, containing a list of categories. Here is a snip of the file with one category.

You can add as many custom categories as you would like, or remove any pre-existing ones. Note that removing categories with punishments 
that were already made is currently unsupported.

```json
{
    "harassment": {
        "displayMaterial": "RED_DYE",
        "level": 10,
        "message": "Harassing other players and/or staff is not permitted",
        "name": "Harassment",
        "requiredPermission": null,
        "scale": "BAN",
        "gsbansCategory": "HARASSMENT",
        "highRisk": true
    }
}
```


#### Punishment Category Schema
| Field              | Field Description                                                                             |
|--------------------|-----------------------------------------------------------------------------------------------|
| displayMaterial    | Any valid minecraft material, used in the `/punish` command.                                  |
| level              | The level of the category, used to weight the punishment in scaling.                          |
| message            | The message to be displayed in the `/punish` gui and the reason shown to the punished player. |
| name               | The display name of the punishment.                                                           |
| requiredPermission | Unused currently                                                                              |
| scale              | BAN or MUTE - indicates the scaling type to use                                               |
| gsbansCategory     | The gamersafer punishment type that this punishment best describes.                           |
| highRisk           | If (when configured) that this punishment should ask if this punishment has a minor involved. |



#### GamerSafer Categories
`
OTHER,
HOSTILITY_THREATS,
HATE_SPEECH,
HARASSMENT,
EXPLICIT_CONTENT,
PROMOTION,
PUNISHMENT_EVASION,
FRAUDS_AND_SCAMS,
CYBERCRIMES,
PROMOTION_SELF_HARM,
EXTREMISM,
CSEA,
CSAM,
CSEM,
ANTI_GAMEPLAY,
HARMING_THE_SERVER,
SELFBOT,
MISINFORMATION,
SPAMMING
`