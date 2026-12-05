# In 3D bằng SLS với Nylon 12 và biochar

**Thiêu kết laser chọn lọc (SLS)** tạo chi tiết từ các lớp bột mỏng. Trong hỗn hợp đang xét, Nylon 12 (polyamide 12, PA12) là pha nhựa nóng chảy và gắn các hạt lại khi nguội. Biochar là pha độn giàu carbon thu được khi nhiệt phân sinh khối. Hai thành phần cùng đi qua bộ rải bột của máy. [Nghiên cứu PA12–biochar (2025)](https://doi.org/10.1016/j.cej.2025.165502).

## Công nghệ, máy và vật liệu in

Máy in 3D nhận các mặt cắt từ mô hình số rồi bổ sung vật liệu theo lớp. Từ “mực” chỉ các vật liệu rất khác nhau tùy cách máy tạo liên kết. [Tổng quan của NIST](https://www.nist.gov/additive-manufacturing/research-areas/technologies).

<div class="scroll">

| Họ công nghệ                    | Vật liệu đầu vào                 | Bộ phận tạo hình                                                      |
|---------------------------------|----------------------------------|-----------------------------------------------------------------------|
| Đùn vật liệu (FDM/FFF)          | Dây hoặc hạt nhựa                | Đầu đùn đặt đường nhựa nóng chảy.                                     |
| Quang trùng hợp (SLA/DLP)       | Nhựa lỏng nhạy sáng              | Laser hoặc máy chiếu đóng rắn mặt cắt.                                |
| Nung chảy trên giường bột (PBF) | Bột polymer hoặc kim loại        | Nguồn nhiệt quét vùng cần liên kết. SLS polymer thuộc họ này.         |
| Phun chất kết dính              | Bột và dung dịch kết dính        | Đầu phun liên kết bột ở vị trí chọn lọc.                              |
| Phun vật liệu                   | Giọt vật liệu tạo hình           | Đầu phun đặt trực tiếp từng giọt rồi vật liệu đông đặc hoặc đóng rắn. |
| Lắng đọng năng lượng định hướng | Dây hoặc bột, thường là kim loại | Nguồn nhiệt làm chảy vật liệu ngay khi cấp.                           |
| Ghép tấm                        | Lá hoặc tấm mỏng                 | Máy liên kết và cắt các lớp theo tiết diện.                           |

</div>

## Một chu kỳ của máy SLS

1.  **Chuẩn bị lớp.** Bộ gia nhiệt đưa giường bột đến gần vùng nóng chảy của polymer. Con lăn hoặc lưỡi gạt trải một lớp bột lên bàn tạo hình. Nếu bột vón hoặc phân tầng, lớp mới có thể có vùng thiếu nhựa.
2.  **Quét mặt cắt.** Hệ quang dẫn tia laser đến các điểm do phần mềm cắt lớp xác định. PA12 nóng chảy cục bộ, các hạt hợp nhất với nhau và với lớp dưới. Độ dày lớp, tốc độ quét và khả năng hấp thụ ở bước sóng của máy cùng ảnh hưởng độ sâu liên kết.
3.  **Lặp lớp và làm nguội.** Bàn hạ xuống, bộ rải cấp bột mới. Bột rời bao quanh đỡ chi tiết có phần nhô ra. Sau khi in, khối bột nguội dần để hạn chế chênh lệch co ngót gây cong vênh.
4.  **Lấy chi tiết và thu hồi bột.** Người vận hành tách bột rời khỏi sản phẩm. Bột thu hồi đã trải qua chu kỳ nhiệt. Muốn tái dùng hỗn hợp PA12–biochar cần kiểm tra cả chất lượng nhựa lẫn sự đồng đều của chất độn.

Các hồ sơ về [máy SLS](https://patents.google.com/patent/US4863538A/en) và [tái sử dụng bột polyamide](https://patents.google.com/patent/EP1642923B1/en) mô tả hai đầu của chu kỳ này.

## Bột Nylon 12 pha biochar

PA12 là polymer bán tinh thể. Khoảng nhiệt giữa nóng chảy và bắt đầu kết tinh giúp lớp vừa quét có thời gian liên kết trước khi co lại. Phép đo nhiệt lượng quét vi sai (DSC) cho biết các chuyển tiếp này. Chẳng hạn, US6245281B1 mô tả bột có điểm nóng chảy 185–189 °C. Đây là đặc tính của vật liệu trong bằng; nhiệt độ đặt của giường bột còn phụ thuộc máy và loại bột. [Hồ sơ Nylon 12](https://patents.google.com/patent/US6245281B1/en).

Baniasadi và cộng sự đã sàng biochar qua lưới 90 µm rồi trộn với bột PA12 ở mức 5, 10, 20 và 30% khối lượng. Nhóm in trên Sinterit Lisa, dùng PA12 nguyên chất làm đối chứng. Mẫu chứa 10% tương ứng với 10 g biochar trong 100 g hỗn hợp. [Phương pháp và số liệu gốc](https://doi.org/10.1016/j.cej.2025.165502).

<div class="scroll">

| Chỉ tiêu               | PA12 đối chứng          | Mẫu pha biochar      | Ý nghĩa                                                                                               |
|------------------------|-------------------------|----------------------|-------------------------------------------------------------------------------------------------------|
| Mô đun kéo             | 1,4 ± 0,1 GPa           | 3,2 ± 0,3 GPa ở 10%  | Mẫu cứng hơn khi chịu kéo.                                                                            |
| Độ bền kéo             | 43,1 ± 1,2 MPa          | 64,7 ± 2,0 MPa ở 10% | Mức tăng khoảng 50% trên mẫu thử của nhóm.                                                            |
| Nhiệt độ đỉnh phân hủy | 445,5 °C                | 454,0 °C ở 30%       | Đỉnh của phép phân tích nhiệt trọng lượng tăng 8,5 °C. Chỉ số này khác nhiệt độ sử dụng của chi tiết. |
| Tác động khí hậu       | Mốc so sánh của mô hình | Giảm tới 66% ở 20%   | Kết quả đánh giá vòng đời có tính lượng carbon sinh học được lưu giữ.                                 |

Kết quả theo chỉ tiêu trong cùng nghiên cứu

</div>

Ở hàm lượng trên 20%, nhóm quan sát thấy hạt biochar kết tụ và xuất hiện khuyết tật ở mặt tiếp xúc với nhựa, đi kèm suy giảm cơ tính. Vì vậy, tỷ lệ đáng khảo sát cho chi tiết chịu kéo và tỷ lệ cho kết quả khí hậu tốt trong mô hình là hai lựa chọn khác nhau. Nguồn sinh khối của pha độn cũng chưa chứng minh khả năng phân hủy sinh học của toàn bộ composite. [Kết quả tại Đại học Aalto](https://research.aalto.fi/en/publications/biochar-reinforced-polyamide-12-composites-for-sustainable-select/).

### Từ mẫu kéo đến chi tiết thực tế

Với một lô biochar mới, có thể bắt đầu bằng cách so kích thước hạt, độ ẩm và độ đều của lớp rải với bột đối chứng. Tiếp đó, in mẫu theo nhiều hướng để đo độ rỗng, sai số kích thước và độ bền giữa các lớp. Với bột thu hồi, theo dõi các chỉ số ấy theo số lần tái dùng. Đối với mục tiêu giảm phát thải, cần tính cả nguồn điện, nguồn sinh khối, năng lượng nghiền sàng, tỷ lệ sản phẩm đạt và cách xử lý cuối vòng đời.

## Danh mục sáng chế đã hết hiệu lực theo hồ sơ tra cứu

Mỗi mã mở văn bản, yêu cầu bảo hộ và lịch sử pháp lý. Các dòng nhóm tài liệu theo câu hỏi kỹ thuật. Nhiều mã có thể cùng xuất phát từ một đơn ưu tiên. Nhãn “Hết thời hạn” và “Do phí duy trì” dịch từ hai trạng thái *Expired – Lifetime* và *Expired – Fee Related* của Google Patents.

<div class="scroll">

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
</colgroup>
<thead>
<tr class="header">
<th>Chủ đề</th>
<th>Mã công bố</th>
<th>Trạng thái ghi nhận</th>
<th>Nội dung liên quan</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<th scope="row">SLA</th>
<td><a href="https://patents.google.com/patent/US4575330A/en">US4575330A</a></td>
<td>Hết thời hạn</td>
<td>Đóng rắn nhựa lỏng theo mặt cắt bằng ánh sáng. Mốc lịch sử của máy quang trùng hợp.</td>
</tr>
<tr class="even">
<th scope="row">Đùn vật liệu</th>
<td><a href="https://patents.google.com/patent/US5121329A/en">US5121329A</a></td>
<td>Hết thời hạn</td>
<td>Đầu đùn cấp vật liệu theo đường chạy. Giải thích vì sao máy FDM dùng dây nhựa.</td>
</tr>
<tr class="odd">
<th scope="row">Phun chất kết dính</th>
<td><a href="https://patents.google.com/patent/US5204055A/en">US5204055A</a></td>
<td>Hết thời hạn</td>
<td>Đầu phun đưa chất kết dính xuống lớp bột. Đây là một cách tạo hình trên giường bột khác với SLS.</td>
</tr>
<tr class="even">
<th scope="row">Máy SLS</th>
<td><a href="https://patents.google.com/patent/US4863538A/en">US4863538A</a><br />
<a href="https://patents.google.com/patent/CA1284868C/en">CA1284868C</a><br />
<a href="https://patents.google.com/patent/US5017753A/en">US5017753A</a></td>
<td>Hết thời hạn</td>
<td>Các hồ sơ về quét chọn lọc lớp bột theo mặt cắt và tạo chi tiết qua nhiều lớp.</td>
</tr>
<tr class="odd">
<th scope="row">Cấp và rải bột</th>
<td><a href="https://patents.google.com/patent/US4938816A/en">US4938816A</a></td>
<td>Hết thời hạn</td>
<td>Cơ cấu hỗ trợ xử lý bột trong máy SLS. Độ đều của lớp rải ảnh hưởng lượng vật liệu có mặt tại từng vị trí quét.</td>
</tr>
<tr class="even">
<th scope="row">Cấp và rải bột</th>
<td><a href="https://patents.google.com/patent/US5053090A/en">US5053090A</a></td>
<td>Do phí duy trì</td>
<td>Hồ sơ tiếp theo về xử lý bột khi thiêu kết laser.</td>
</tr>
<tr class="odd">
<th scope="row">Quét chéo</th>
<td><a href="https://patents.google.com/patent/US5155324A/en">US5155324A</a></td>
<td>Do phí duy trì</td>
<td>Đổi hướng quét giữa các lớp. Đường quét là biến cần ghi lại khi so sánh cơ tính.</td>
</tr>
<tr class="even">
<th scope="row">Nhiều vật liệu</th>
<td><a href="https://patents.google.com/patent/US4944817A/en">US4944817A</a></td>
<td>Hết thời hạn</td>
<td>Thiêu kết chọn lọc hệ nhiều vật liệu. Cần đọc các thành phần bắt buộc trong yêu cầu bảo hộ khi đối chiếu với một composite.</td>
</tr>
<tr class="odd">
<th scope="row">Chế tạo bột</th>
<td><a href="https://patents.google.com/patent/US4334056A/en">US4334056A</a></td>
<td>Hết thời hạn</td>
<td>Kết tủa bột polyamide cho ứng dụng phủ. Hồ sơ PA12–SLS dẫn lại kỹ thuật tiền thân này.</td>
</tr>
<tr class="even">
<th scope="row">Polymer bán tinh thể</th>
<td><a href="https://patents.google.com/patent/US5527877A/en">US5527877A</a><br />
<a href="https://patents.google.com/patent/US5648450A/en">US5648450A</a></td>
<td>Hết thời hạn</td>
<td>Liên hệ đỉnh nóng chảy và tái kết tinh với khả năng tạo chi tiết đặc. US5648450A nêu các polyolefin cụ thể trong yêu cầu bảo hộ.</td>
</tr>
<tr class="odd">
<th scope="row">Nylon 12</th>
<td><a href="https://patents.google.com/patent/US6245281B1/en">US6245281B1</a><br />
<a href="https://patents.google.com/patent/EP0911142B1/en">EP0911142B1</a><br />
<a href="https://patents.google.com/patent/CA2251405C/en">CA2251405C</a><br />
<a href="https://patents.google.com/patent/JP3634969B2/en">JP3634969B2</a></td>
<td>Hết thời hạn</td>
<td>Các hồ sơ cùng xuất phát từ ưu tiên Đức ngày 27/10/1997. Bản Mỹ giới hạn PA12 bằng điểm nóng chảy, enthalpy nóng chảy và điểm đông đặc.</td>
</tr>
<tr class="even">
<th scope="row">Nylon 12 tại Đức</th>
<td><a href="https://patents.google.com/patent/DE19747309B4/en">DE19747309B4</a></td>
<td>Do phí duy trì</td>
<td>Bằng Đức cùng ưu tiên với US6245281B1. Lý do chấm dứt được ghi riêng cho hồ sơ Đức.</td>
</tr>
<tr class="odd">
<th scope="row">Công bố quốc gia từ bằng EP</th>
<td><a href="https://patents.google.com/patent/ES2245014T3/en">ES2245014T3</a><br />
<a href="https://patents.google.com/patent/DE59812975D1/en">DE59812975D1</a></td>
<td>Hết thời hạn</td>
<td>Bản ghi Tây Ban Nha và Đức liên quan EP0911142B1. Hai mã này thuộc cùng nhánh châu Âu.</td>
</tr>
<tr class="even">
<th scope="row">Tái dùng bột</th>
<td><a href="https://patents.google.com/patent/EP1642923B1/en">EP1642923B1</a></td>
<td>Hết thời hạn</td>
<td>Kiểm soát nhóm chức đầu mạch của polyamide để cải thiện khả năng tái dùng bột đã qua gia nhiệt.</td>
</tr>
<tr class="odd">
<th scope="row">Bột cho tạo hình theo lớp</th>
<td><a href="https://patents.google.com/patent/US8710144B2/en">US8710144B2</a></td>
<td>Hết thời hạn</td>
<td>Thiết kế bột vừa dễ chảy khi rải vừa tạo chi tiết có tính chất cơ hoặc nhiệt mong muốn. Hữu ích khi đánh giá ảnh hưởng của pha độn.</td>
</tr>
</tbody>
</table>

</div>

## Phạm vi và cách kiểm tra tiếp

Tra cứu ngày 05/12/2026, xuất phát từ các từ khóa *selective laser sintering*, *polyamide 12*, *nylon-12*, *biochar*, *carbon black* và *powder recycling*. Danh mục theo các hồ sơ gốc, ưu tiên, đơn liên quan và tài liệu được dẫn. Trọng tâm là SLS polymer; các bằng SLA, đùn và phun chất kết dính cung cấp mốc so sánh. Đây là danh mục các hồ sơ tìm được, chưa bao quát toàn bộ sáng chế trên thế giới.

**Riêng PA12–biochar:** nguồn trực tiếp tìm được là bài báo thực nghiệm năm 2025. Chưa xác minh được bằng đã hết hạn có yêu cầu bảo hộ nêu cụ thể cả SLS, PA12 và biochar. Hồ sơ Đức [DE102004009234A1](https://patents.google.com/patent/DE102004009234A1/en) nói về *carbon black* (muội than), một chất độn khác, và mang trạng thái đơn đã rút. Vì thế tài liệu này chỉ dùng để đối chiếu kỹ thuật.

**Hiệu lực theo lãnh thổ.** Nhãn trạng thái trong bảng là dữ liệu tổng hợp. Khi đánh giá một máy hay công thức cụ thể, cần đối chiếu từng yêu cầu bảo hộ, thành viên cùng họ và sự kiện pháp lý ở nơi sản xuất hoặc bán. Với bằng EP, tra tình trạng sau cấp ở từng nước qua [EPO Federated Register](https://www.epo.org/en/searching-for-patents/legal/register/documentation/federated-register). Với Việt Nam, tra theo người nộp đơn, số ưu tiên và số đơn quốc tế trên [WIPO Publish của Cục Sở hữu trí tuệ](https://wipopublish.ipvietnam.gov.vn/wopublish-search/public/patents). Chưa xác minh quyền tương ứng tại Việt Nam cho các hồ sơ trong bảng.
