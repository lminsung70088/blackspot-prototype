# 음식책의 출처와 이용 조건

두 파일은 이용 조건이 달라 섞지 않는다. 한 줄에 음식 하나, 칸은 탭으로 나눈다: 번호, 이름, 회사, 단위(/ml), 한 단위의 무게, 100g(ml)의 열량·탄수화물·단백질·지방·당류·나트륨(mg)·식이섬유·포화지방. 빈 칸은 모름이다.

- `foods.txt`: 식품의약품안전처 식품영양성분 데이터베이스(K-FCDB). `USDA-` 로 시작하는 몇 줄은 미국 농무부 FoodData Central(CC0). 확인한 날 2026-12-25. 번호 뒤에 `+숫자`가 붙은 줄은 같은 값을 흔히 부르는 이름으로 한 번 더 적은 것이다. 술 한 잔과 밥 한 공기의 무게는 우리가 정했다.
- `foods_open.txt`: © Open Food Facts contributors (https://world.openfoodfacts.org). 한국 제품만 골라 정리한 자료이며 [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) 조건으로 나눈다. 확인한 날 2026-12-25.
