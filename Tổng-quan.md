Welcome to the OOP---TETRIS-GAME wiki!
## Về Tetris game
* Game board: nơi chứa các khối gạch rơi xuống
* Tetromino: là những khối có hình thù rơi xuống có 7 loại: L, J, O, T, S, Z, I, mỗi loại có màu sắc khác nhau, các khối có thể bị xoay (theo chiều kim đồng hồ), di chuyển sang phải, sáng trái
* Game tick: khoản thời gian một khối tetromino rơi xuống thêm một ô, sau khi khối hiện tại rơi xuống tận cùng, chạm đáy hoặc các khối đã hạ cánh, nó sẽ bị gắn lại và một khối khác sẽ rơi xuống từ chính giữa của cạnh trên Game Board.
* Ăn điểm: Khi một hàng bị lấp đầy, bạn sẽ được ăn điểm, số hàng hoàn thành tối đa 4 hàng, các hàng được lắp đầy sẽ biến mất
* Game Over: Trò chơi kết thúc khi lượng khối đã rơi xuống chồng chất lên đến mức chạm vào cạnh trên cùng của Game Board, và khối mới không thể rơi xuống được nữa

## Các class trong tetris game
1. class Board: 
* properties: row, column,...
* method: test_addTetromino, addTetromino, reomoveFullRow, updateview
2. class Point - save x and y
3. class Tetromino 
* properties: (updating)
* method: move, rotate (updating)
4. class Tetris
* properties: (updating)
* method: checkCollision, newFallingTetromino, play, pause
* Link tham khảo: https://codereview.stackexchange.com/questions/199737/tetris-game-demonstrating-oop-principles

## Các chức năng liên quan
1. General game play
* Start the game
* pause the game
* random falling shape
2. Shape
* rotate
* move left, right down
3. Board
* Positioning on the board
* ran out of space

## Yêu cầu của project
1. Basic: 
* start the game
* get a random falling shape every x second
* rotate the shape
* move the shape left, right, down
* pause the game
* see the next shape that will fall
* clear complete lines from board (no spaces across a row)
* keep track of the number of lines cleared
* recognize when the player has lost the game (ran out of space)
2. Có chức năng chọn đô khó theo level 0-5 ( tham khảo bên ngoài để xác định độ khó khi choi với máy)
3. Thêm chức năng choi từ xa (login vào máy đang mở và chơi từ xa qua Internet ( nếu kịp thời gian)
4. Thêm tính năng nghe nhạc khi đang chơi ( them tính năng music trên Menu) ví dụ bấm vào Music thì xuất hiện Panel(panel này chỉ là demo, các bạn phải chinh lai) và có thể them nhạc (playlist) để nghe
