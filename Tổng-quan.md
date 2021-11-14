Welcome to the OOP---TETRIS-GAME wiki!
## Về Tetris game
* Game board: nơi chứa các khối gạch rơi xuống
* Tetromino: là những khối có hình thù rơi xuống có 7 loại: L, J, O, T, S, Z, I, mỗi loại có màu sắc khác nhau, các khối có thể bị xoay (theo chiều kim đồng hồ), di chuyển sang phải, sáng trái
* Game tick: khoản thời gian một khối tetromino rơi xuống thêm một ô, sau khi khối hiện tại rơi xuống tận cùng, chạm đáy hoặc các khối đã hạ cánh, nó sẽ bị gắn lại và một khối khác sẽ rơi xuống từ chính giữa của cạnh trên Game Board.
* Ăn điểm: Khi một hàng bị lấp đầy, bạn sẽ được ăn điểm, số hàng hoàn thành tối đa 4 hàng, các hàng được lắp đầy sẽ biến mất
* Game Over: Trò chơi kết thúc khi lượng khối đã rơi xuống chồng chất lên đến mức chạm vào cạnh trên cùng của Game Board, và khối mới không thể rơi xuống được nữa