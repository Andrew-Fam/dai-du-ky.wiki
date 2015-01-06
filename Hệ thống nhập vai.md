# Cách đánh:

Không phải click chuột liên tục là đánh, mà khi đối phương ra đòn, hoặc có cơ hội cho mình ra đòn, đối tượng ra đòn/đỡ đòn sẽ sáng lên, va mình phải click/tap vô đối tượng để đỡ/ra đòn. Chỉ khi sáng thì click vô mới có hiệu lực. Tuỳ theo chỉ số của trang bị và chỉ số giữa mày và đối phương mà thời gian hiển thị nhanh chậm khác nhau, từ đó quyết định trận đánh là dễ hay khó. Cầm đồ cùi mà đánh đối thủ mạnh, hoặc cầm đồ mạnh nhưng quá sức cũng khó mà đánh thắng được vì thời gian sáng sẽ ngắn khó mà click kịp.

# Chỉ số nhân vật:

Mỗi chỉ số sẽ có 2 giá trị, một giá trị hiện thời và 1 giá trị tối đa.

Chỉ số căn bản:

* **Sức mạnh:** Ảnh hưởng đến độ chính xác và tốc độ của mày.
* **Sức bền:** Ảnh hưởng tới tốc độ giảm **Sức mạnh** của mày.
* **Sức hồi phục:** Ảnh hưởng tới tốc độ hồi phục **Sức bền** & **Mức tỉnh táo** của mày.
* **Mức tỉnh táo:** Ảnh hưởng tới độ chính xác của mày. Mức nhỏ nhất là bất tỉnh.

Chỉ số chiến đấu:

* **Tốc độ:** Bị ảnh hưởng bởi **Trọng lượng** của vũ khí/khiên và **Sức mạnh** của mày. Quyết định thời gian sáng của mục tiêu.
* **Di chuyển:** Ảnh hưởng trực tiếp tới tốc độ di chuyển của mày. Bị ảnh hưởng bởi tổng trong lượng inventory và **Sức mạnh** của mày.
* **Độ chính sác:** Bị ảnh hưởng bởi **Sức mạnh** và **Mức tỉnh táo**. Chỉ số này càng cao thì tỉ lệ ra đòn có sát thương (tức là không bị đỡ) càng lớn.

Các hiệu ứng ảnh hưởng đến chỉ số:

* **Chảy máu:** giảm dần **Mức tỉnh táo** theo thời gian. Có thể dùng item cầm máu để giải.
* **Gãy xương:** giảm **Sức mạnh** và **Sức bền** ngay lập tức, phục hồi dần theo thời gian, có thể dùng item hoặc đi thầy thuốc để phục hồi nhanh hơn.
* **Chấn động:** giảm **Mức tỉnh táo** ngay lập tức. Tuỳ **Sức hồi phuc** mà hồi phục nhanh hay chậm.

# Hệ thống vũ khí

Mỗi vũ khí có 4 chỉ số: "Độ bén", "Độ cứng", "Chất Lượng", và "Trọng lượng".

* **Độ Bén:** Càng bén thì càng dễ 1 hit kill.

* **Độ Cứng:** Càng cứng thì càng lâu hư khi sử dụng, nhanh làm hỏng giáp đối phương và gây 1 hit kill. (ví dụ cây búa thì dù có độ bén thấp thì vẫn có khả năng gây 1 hit kill (đập phát bể đầu), còn nếu 1 cây kiếm xịn có độ bén cao và độ cứng cũng cao thì khả năng 1 hit kill càng cao hơn.

* **Chất Lượng:** **Độ bén** và **Độ cứng** giảm theo số lần sử dụng. Ví dụ, khi đòn đánh của mình bị đỡ khoảng 1 chục lần gì đó, thì vũ khí sẽ bớt cứng 1 tí. **Chất Lượng** của vũ khí quyết định sau bao nhiêu lần thì **Độ bén** & **Độ cứng** sẽ bị giảm. 

* **Trọng Lượng:** Áp dụng cho tất cả các loại vũ khí. Tỉ lệ giữa Sức mạnh/Trọng lượng càng nhỏ thì ra đòn càng nhanh. Nhanh hay chậm còn tuỳ vào phản ứng của người chơi, nhưng tỉ lệ đó càng nhỏ thì người chơi càng đỡ phải canh khi ra đòn (tức là sẽ dễ chơi hơn).

Đối với giáp, khiên, có 4 chỉ số:

* **Độ Cứng:** Nếu độ cứng lớn hơn hoặc bằng vũ khí đánh vào thì mới có tác dụng đỡ, còn không thì sẽ chịu full tác động cũa hit đó (bị thương hay chết luôn).

* **Mức che phủ:** Mức che phủ quyết định chance đỡ của nhân vật. Ví dụ, 1 món đồ có mức che phủ là 40% thì tức là 40% đòn đánh của đối phương sẽ bị chặn bởi món đồ (còn chặn có được hay không thì tuỳ vào tương quan độ cứng của món đồ và vũ khí). Mức che phủ sẽ khác nhau tuỳ loại đồ: ví dụ 1 cái bao tay thì mức che phủ giao động từ 6% - 10%, 1 cái nón thì mức che phủ giao động từ 10% - 20% etc. etc. vậy nó mới thực tế. Mức che phủ này hoạt động 1 cách bị động, tức là sẽ được tính tới khi mà mày không bấm kịp để đỡ đòn khi mà đối phương sáng lên. Còn nếu mày bấm kịp lúc thì chắc chắn sẽ đỡ được đòn đó (bằng khiên hoặc vũ khí mày đang cầm nếu như mày không có khiên).

* **Chất Lượng:** Tác dụng giống như đối với vũ khí. 

* **Trọng Lượng:** Nếu là trang phục thì sẽ ảnh hưởng tốc độ di chuyển, còn nếu là khiên thì sẽ tác dụng giống với vũ khí (càng nhẹ càng dễ chơi).

# Phật tính

Giết người nhiều, đánh người vô cớ, ăn thịt, chọn giải pháp bạo lực thì Phật tính giảm. Chọn giải pháp hoà bình, giúp người, ăn chay, bố thí nhiều thì Phật tính tăng. Phật tính đủ cao thì sẽ được 1 số bonus trong các nhiệm vụ và unlock được 1 chuỗi nhiệm vụ thỉnh kinh đặc biệt và Niết Bàn ending.

Các cấp độ Phật tính được chia theo hệ thống thứ bậc của phật giáo (chú tiểu, trụ trì, a la hán, tỳ kheo v.v. cái này phải nghiên cứu chính xác thêm). Mỗi cấp bậc sẽ có thêm bonus khác nhau. Để unlock 1 cấp bậc, phải thực hiện 1 nhiệm vụ của cấp bậc đó (thường là liên quan đến sacrifice môt cái gì đó của nhân vật, như là giảm 1 chỉ số xuống rất thấp, cho hết 90% tài sản, etc. etc. kiểu như là làm cho người chơi phải thấy là đang hy sinh thật sự).

#Thời gian

Game có hệ thống ngày đêm. Một số nhiệm vụ và chỉ số và gameplay feature sẽ chịu ảnh hưởng trực tiếp từ hệ thống ngày đêm.