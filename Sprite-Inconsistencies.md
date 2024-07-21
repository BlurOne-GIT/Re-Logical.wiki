# Fidelity Levels

In Re-Logical, the player has the option to customize the visual fidelity compared to the original game, and how much of it will be fixed. There are four of these fidelity levels, listed with their fixes below.

# Faithful
The game will faithfully replicate the original, with no modifications or fixes applied.

# Intended
This level addresses discrepancies between how sprites appear in the sprite sheet or other platforms versus in-game. Sprites remain unaltered from their original sheet appearance. This is the default fidelity level.

### Holder
In-game, the border used for the colour forecast and the directional arrows is missing the first row of pixels from the full sprite, which we can see in the sprite sheet.

| In-game | Intended |
| :-----: | :------: |
| ![image](https://github.com/BlurOne-GIT/Re-Logical/assets/61806094/f1396c01-fc79-4811-8368-7537f1a49744) | ![image](https://github.com/BlurOne-GIT/Re-Logical/assets/61806094/513cfe3f-65e5-4a59-9fdd-314d8df0fcf1) |
| ![image](https://github.com/BlurOne-GIT/Re-Logical/assets/61806094/87ded148-3ffe-410d-ab70-9abfee476fc7) | ![image](https://github.com/BlurOne-GIT/Re-Logical/assets/61806094/c5ff805c-0742-4a1e-b99a-4b118636bbd9) |
| ![image](https://github.com/BlurOne-GIT/Re-Logical/assets/61806094/9492080c-5075-4729-aec3-739e4d4a6e5a) | ![image](https://github.com/BlurOne-GIT/Re-Logical/assets/61806094/c82af771-caf3-488b-98ec-9c64e50bd6d6) |
<br/>

### Cross teleporter
In the sprite sheet, the cross teleporter does not exist, it is made in real time by rendering the horizontal arrows on top of the vertical teleporter. However, the horizontal arrows are badly cropped.

| In-game | Intended |
| :-----: | :------: |
| ![image](https://github.com/BlurOne-GIT/Re-Logical/assets/61806094/9b18b980-62c4-49e4-89b8-0fb03183c26f) | ![image](https://github.com/BlurOne-GIT/Re-Logical/assets/61806094/89ac85d4-08c3-4547-ad35-1d9540096d55) |
<br/>

### Hour-glass falling sand
There is a one pixel gap between the sand stored in the top bulb and the stream of falling sand in the bottom bulb. The stream can be seen correctly drawn in the DOS version of Log!cal.

| DOS | In-game | Intended |
| :-: | :-----: | :------: |
| ![image](https://github.com/user-attachments/assets/28a06776-7527-4210-b68c-3ae5d788784a) | ![image](https://github.com/user-attachments/assets/ad766e2a-6c85-443d-978d-4866ccb87a43) | ![image](https://github.com/user-attachments/assets/9d5dd154-04ec-4d05-82d0-b4dd8384e365) |
<br/>

# Refined
This level includes the Intended fixes and goes further by addressing inconsistencies in sprite appearance within the sprite sheet. It corrects issues such as stray, missing, or misplaced pixels.

### Explosions

Spinner explosions in all of the graphic sets have pixel inconsistencies.

| In-game | Refined |
| :-----: | :-----: |
| ![image](https://github.com/user-attachments/assets/e8d66e9e-92a5-40a0-9dfe-0b2347669922) | ![image](https://github.com/user-attachments/assets/4e873a8b-d718-42fe-be2f-78eacc83d562) |
| ![image](https://github.com/user-attachments/assets/a6d5a2c1-a5b7-45cf-87f4-ca3d0d09bb16) | ![image](https://github.com/user-attachments/assets/66582513-2a6f-4c37-a081-d62a94e5b720) |
| ![image](https://github.com/user-attachments/assets/4c378a8e-ebe7-442d-a63a-aab17b741c2d) | ![image](https://github.com/user-attachments/assets/2e8982d2-4b00-4124-a348-e7de6962634c) |
| ![image](https://github.com/user-attachments/assets/126976bc-b953-49d6-9284-1a9547956581) | ![image](https://github.com/user-attachments/assets/90f999da-4895-4598-ac2d-029ffb06a277) |
| ![image](https://github.com/user-attachments/assets/989f9dcc-6df2-4f3b-be29-0706591b1b35) | ![image](https://github.com/user-attachments/assets/7759b96d-8e89-4eac-be6e-2b42c9b9e9db) |
| ![image](https://github.com/user-attachments/assets/bd179558-bf53-43f2-8514-3b7a7219690e) | ![image](https://github.com/user-attachments/assets/a7ef41f2-cc44-485c-b9e5-a65b954ca5e4) |
| ![image](https://github.com/user-attachments/assets/6a3fe2f7-ed11-48da-b0d3-be010d807f89) | ![image](https://github.com/user-attachments/assets/590c6f60-8cfb-4959-904b-331c8d02f1dc) |
<br/>

### Spinner

The spinner from the first Graphic Set has two problems. The first one has the darkest shade of color replaced by transparent, seen as black in-game. The second and lesser one is an incorrectly placed pixel at the top left, inconsistent with the background of the regular block. In-game, this problem is fixed upon exploding the spinner because of the exploded layer, which does not have that erroneous pixel.

| Sprite sheet | In-game | Refined |
| :----------: | :-----: | :-----: |
| ![image](https://github.com/BlurOne-GIT/Re-Logical/assets/61806094/8dc5e357-1bf7-43d9-adda-5cef0d2af6dc) | ![image](https://github.com/BlurOne-GIT/Re-Logical/assets/61806094/3871fef8-387a-4446-990d-8dab664ded0d) | ![image](https://github.com/BlurOne-GIT/Re-Logical/assets/61806094/616f2a32-725a-4f6a-aa64-7994c0bad3c2) |
<br/>

### Hour-glass
In the hour-glass from the first Graphic Set, the bottom bulb's light reflection is vertically offset by a pixel.

| Reference | Full | Empty | Refined |
| :-------: | :--: | :---: | :-----: |
| ![image](https://github.com/user-attachments/assets/dd772e90-b89a-4128-b34e-141d6f25a82e) | ![image](https://github.com/user-attachments/assets/b7ffa46b-6808-4414-9746-c6ded830cb8c) | ![image](https://github.com/user-attachments/assets/ada7902e-4c2e-49fd-8ac8-010a75f5a7e8) | ![image](https://github.com/user-attachments/assets/cbfd9698-1849-42c1-b37e-9f3d440fbf1a) |
<br/>

# Remastered
This level combines the Intended and Fixed fixes. Additionally, it introduces changes worthy of a remaster, such as complete backgrounds, added variants for previously missing sprites, and symmetry improvements.

### Vertical and Horizontal Pipe Alternatives

The vertical and horizontal pipes from the first Graphic Set are missing their alternativa sprite (in the sprite sheet they look exactly the same as the default sprite).

|     | Default | Alternative (Remastered) |
| :-: | :-----: | :----------------------: |
| Reference | ![image](https://github.com/BlurOne-GIT/Re-Logical/assets/61806094/c93528f8-35cc-4671-a6f9-ae5f4123db19) | ![image](https://github.com/BlurOne-GIT/Re-Logical/assets/61806094/436f67eb-49e0-421a-98f6-d3d7a5d602ee) |
| Vertical | ![image](https://github.com/BlurOne-GIT/Re-Logical/assets/61806094/42ef9540-4553-409c-a91b-c25a446bd73d) | ![image](https://github.com/BlurOne-GIT/Re-Logical/assets/61806094/9a265087-6754-4e47-821e-fa3d0917f08b) |
| Horizontal | ![image](https://github.com/BlurOne-GIT/Re-Logical/assets/61806094/68688883-49dd-4ff6-b790-8d5618a732e1) | ![image](https://github.com/BlurOne-GIT/Re-Logical/assets/61806094/4f8dc8f2-f710-4337-a809-a27e4c32f434) |
<br/>

### Explosions
When the explosion is at its maximum size, the size of the sprite is not enough to contain some of the outer pixels.

|     | Refined | Remastered |
| :-: | :-----: | :--------: |
| Sprite sheet | ![image](https://github.com/user-attachments/assets/295f31cf-97ff-4142-9cc8-fe7f942cbd65) | ![image](https://github.com/user-attachments/assets/36697541-89c1-4592-94c5-6d9758014ebd) |
| In-game | ![image](https://github.com/user-attachments/assets/4705ae9c-8710-4a6a-8705-4d9093846f09) | ![image](https://github.com/user-attachments/assets/edf56183-1ffa-4734-b133-15dca93d5327) |
