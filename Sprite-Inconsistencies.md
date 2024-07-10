# Common

These sprite inconsistencies are present independently of the Graphic Set.

### Holder
In-game, the border used for the next ball indicator and the bumpers is missing the first row of pixels from the full sprite, which we can see in the sprite sheet.

| In-game | Intended |
| :---: | :---: |
| ![image](https://github.com/BlurOne-GIT/Re-Logical/assets/61806094/f1396c01-fc79-4811-8368-7537f1a49744) | ![image](https://github.com/BlurOne-GIT/Re-Logical/assets/61806094/513cfe3f-65e5-4a59-9fdd-314d8df0fcf1) |
| ![image](https://github.com/BlurOne-GIT/Re-Logical/assets/61806094/87ded148-3ffe-410d-ab70-9abfee476fc7) | ![image](https://github.com/BlurOne-GIT/Re-Logical/assets/61806094/c5ff805c-0742-4a1e-b99a-4b118636bbd9) |
| ![image](https://github.com/BlurOne-GIT/Re-Logical/assets/61806094/9492080c-5075-4729-aec3-739e4d4a6e5a) | ![image](https://github.com/BlurOne-GIT/Re-Logical/assets/61806094/c82af771-caf3-488b-98ec-9c64e50bd6d6) |

### Cross teleporter
In the sprite sheet, the cross teleporter does not exist, it is made in real time by rendering the horizontal arrows on top of the vertical teleporter. However, the horizontal arrows are badly cropped.

| In-game | Intended |
| :---: | :---: |
| ![image](https://github.com/BlurOne-GIT/Re-Logical/assets/61806094/9b18b980-62c4-49e4-89b8-0fb03183c26f) | ![image](https://github.com/BlurOne-GIT/Re-Logical/assets/61806094/89ac85d4-08c3-4547-ad35-1d9540096d55) |


# Graphic Set Specific

## Graphic Set 1

### Spinner

The spinner from the first Graphic Set has two problems. The first one has the darkest shade of color replaced by transparent, seen as black in-game. The second and lesser one is an incorrectly placed pixel at the top left, inconsistent with the background of the regular block. In-game, this problem is fixed upon exploding the spinner because of the exploded layer, which does not have that erroneous pixel.

| Sprite sheet | In-game | Intended |
| :---: | :---: | :---: |
| ![image](https://github.com/BlurOne-GIT/Re-Logical/assets/61806094/8dc5e357-1bf7-43d9-adda-5cef0d2af6dc) | ![image](https://github.com/BlurOne-GIT/Re-Logical/assets/61806094/3871fef8-387a-4446-990d-8dab664ded0d) | ![image](https://github.com/BlurOne-GIT/Re-Logical/assets/61806094/616f2a32-725a-4f6a-aa64-7994c0bad3c2) |