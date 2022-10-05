## Position of a Piece

The position of a piece is the **absolute** position of the top-left block in the **playfield**.
* **pX**: X value of the piece position
* **pY**: Y value of the piece position

![image](https://user-images.githubusercontent.com/33775203/193991773-99a15091-2bb3-4ae4-bb3e-c35d9f238846.png)

## Position of a Block

The position of a block is the **relative** position in the **piece**. 
* **bx**: x value of the block position
* **by**: y value of the block position

Therefore, the **absolute** position of a block in the **playfield** is 
* **bX**: = pX + bx
* **bY**: = pY + by

![image](https://user-images.githubusercontent.com/33775203/193991852-bdb3e5f7-3331-4d01-83c7-308e937c7c62.png)
