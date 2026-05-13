# cultural_ecology
현대 사회의 문화적 파편화에 대한 통계적 방법 - 신부족주의와 생태학을 중심으로
공부하기 싫어서 만들었어여

## 📊 시뮬레이션 결과 시각화
코드를 실행하면 다음과 같은 네 가지 주요 지표를 시각화합니다:
1.  **Tribe Population Dynamics:** 시간 흐름에 따른 각 집단의 인원수 변화.
2.  **Tolerance Radius Dynamics:** 각 집단의 허용 범위($e$) 변화 추이.
3.  **Alienation Dynamics:** 집단 내 소외율($\delta$) 변화.
4.  **Final Normative Distribution:** 시뮬레이션 종료 시점의 규범적 위치 분포.

### 선행 조건
이 코드를 실행하려면 아래 R 패키지가 설치되어 있어야 합니다:
```R
install.packages(c("dplyr", "ggplot2", "dbscan"))
