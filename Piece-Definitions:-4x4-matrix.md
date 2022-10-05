A 4x4 matrix in bits is used to define Tetris pieces. Every row, with 4 bits, could be represented by a hex value.

For example,  `0 1 0 0` is `0x4`.

And, **T** shape could be defined as

> ![image](https://user-images.githubusercontent.com/33775203/193985896-1b51c62f-bf53-4dd1-a38a-bffc7aae3b88.png)

In this project, we also have a few extra rules:
* Keep left: _(except I shape)_
* Keep top: _(except I shape)_

Below are more definitions:
![image](https://user-images.githubusercontent.com/33775203/193986020-e9456357-0aab-413c-8cfe-b3af12665be5.png)
