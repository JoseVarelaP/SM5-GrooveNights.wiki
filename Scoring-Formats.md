<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/JoseVarelaP/SM5-GrooveNights/ScoreFormatsHeader.png">
</p>

In Groovenights, you have a selection of 4 Scoring formats, that do NOT change the weights of the score. They only change the way it is presented.

## Normal
This is the standard ITG method. from 0 to 100.

## Reverse Scoring ([Function](https://github.com/JoseVarelaP/SM5-GrooveNights/blob/dca2d78b1d492d79346ba87d6505c6e30f408fae/Modules/Gameplay.CalculatePercentage.lua#L13-L18))
This one starts at 100. and will decrease depending on which notes you hit that are not Fantastics.

## Real Time Scoring ([Function](https://github.com/JoseVarelaP/SM5-GrooveNights/blob/dca2d78b1d492d79346ba87d6505c6e30f408fae/Modules/Gameplay.CalculatePercentage.lua#L19-L23))
Starts at 0, upon hitting notes, your score will update depending on the score achieved versus the best possible score of the notes you've just hit.
Examples of this method of scoring include many rhythmn games like osu!, where it updates based on your best accuracy along the song.

## Flat Scoring ([Function](https://github.com/JoseVarelaP/SM5-GrooveNights/blob/dca2d78b1d492d79346ba87d6505c6e30f408fae/Modules/Gameplay.CalculatePercentage.lua#L24-L32))
Similar to Clone Hero or Simply Love's Beginner mode, the only thing that matters here is getting a Full Combo.

## Considerations
* As stated before, these **DO NOT** change the weights of the score, they only change the way it is presented to the player, and thus, on certain scoring formats like Flat Scoring, during Gameplay and upon reaching Evaluation, the real score will be shown. On Gameplay it will be shown as a second, smaller percentage below the Format Score chosen.

<p align="center">
  <img src="https://cdn.discordapp.com/attachments/620393510939656232/667584064307593266/Captura_de_pantalla_2020-01-16_22-19-37.png">
</p>