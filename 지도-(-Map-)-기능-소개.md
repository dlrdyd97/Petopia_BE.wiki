## ✔️지도
* 카카오맵 API 연동
* DB에 저장되어있는 장소데이터를 가져와 위도와 경도를 바탕으로 지도에 마커를 표시
* ``JPA``를 이용하여 DB에서 데이터를 추출
* 인포윈도우 클릭 시 상세정보 페이지로 이동
* 지역 선택시 해당 지역으로 이동 후 마커 표시

## 📷 사진
<details>
  <summary><b>이미지</b></summary>
<div>
<img src="https://github.com/dlrdyd97/Petopia_BE/assets/121559376/e7e28a32-0422-46c3-b9ab-66a361041a01">
</div>
<img src="https://github.com/dlrdyd97/Petopia_BE/assets/121559376/03f84bb2-69bd-48e3-bebc-f2524e96eb82">
<img src="https://github.com/dlrdyd97/Petopia_BE/assets/121559376/30b21c28-5370-4075-b919-097263c0f40b">
</details>

## 💻 코드
<details>
  <summary><b>MapDTO.java</b></summary>
<div markdown="1">

```
function test() {
  console.log("notice the blank line before this function?");
}
```

</div>
</details>


<details>
  <summary><b>MapRepository.java</b></summary>
<div markdown="1">     
  
```java
public class MapDTO {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
}
```

</div>
</details>





