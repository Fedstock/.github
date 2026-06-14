FedStock

안녕하세요! 팀 늦게시작했조입니다.

👥 팀원 소개

<table style="table-layout:fixed;width:100%;border-collapse:collapse;">
<tr>
<td align="center" width="33%" style="vertical-align:top;padding:0;">
<div style="width:100%;height:280px;border:1px solid #30363d;border-radius:10px;padding:12px;box-sizing:border-box;">
<a href="https://github.com/Ohjackson">
<img src="https://avatars.githubusercontent.com/Ohjackson?s=200" width="100" height="100" style="border-radius:50%;object-fit:cover;" alt="Ohjackson"/>
</a>
<div style="margin-top:10px;"><b>Team Member</b></div>
<div><a href="https://github.com/Ohjackson">@Ohjackson</a></div>
<div><sub>안재현</sub></div>
</div>
</td>
<td align="center" width="33%" style="vertical-align:top;padding:0;">
<div style="width:100%;height:280px;border:1px solid #30363d;border-radius:10px;padding:12px;box-sizing:border-box;">
<a href="https://github.com/RyuGernwoo">
<img src="https://avatars.githubusercontent.com/RyuGernwoo?s=200" width="100" height="100" style="border-radius:50%;object-fit:cover;" alt="RyuGernwoo"/>
</a>
<div style="margin-top:10px;"><b>Team Member</b></div>
<div><a href="https://github.com/RyuGernwoo">@RyuGernwoo</a></div>
<div><sub>류건우</sub></div>
</div>
</td>
<td align="center" width="33%" style="vertical-align:top;padding:0;">
<div style="width:100%;height:280px;border:1px solid #30363d;border-radius:10px;padding:12px;box-sizing:border-box;">
<a href="https://github.com/HEEJINO">
<img src="https://avatars.githubusercontent.com/HEEJINO?s=200" width="100" height="100" style="border-radius:50%;object-fit:cover;" alt="HEEJINO"/>
</a>
<div style="margin-top:10px;"><b>Team Member</b></div>
<div><a href="https://github.com/HEEJINO">@HEEJINO</a></div>
<div><sub>문희진</sub></div>
</div>
</td>
</tr>
<tr>
<td align="center" width="33%" style="vertical-align:top;padding:0;">
<div style="width:100%;height:280px;border:1px solid #30363d;border-radius:10px;padding:12px;box-sizing:border-box;">
<a href="https://github.com/kimjunu10">
<img src="https://avatars.githubusercontent.com/kimjunu10?s=200" width="100" height="100" style="border-radius:50%;object-fit:cover;" alt="kimjunu10"/>
</a>
<div style="margin-top:10px;"><b>Team Member</b></div>
<div><a href="https://github.com/kimjunu10">@kimjunu10</a></div>
<div><sub>김준우</sub></div>
</div>
</td>
<td align="center" width="33%" style="vertical-align:top;padding:0;">
<div style="width:100%;height:280px;border:1px solid #30363d;border-radius:10px;padding:12px;box-sizing:border-box;">
<a href="https://github.com/Two-Silver">
<img src="https://avatars.githubusercontent.com/Two-Silver?s=200" width="100" height="100" style="border-radius:50%;object-fit:cover;" alt="Two-Silver"/>
</a>
<div style="margin-top:10px;"><b>Team Member</b></div>
<div><a href="https://github.com/Two-Silver">@Two-Silver</a></div>
<div><sub>이은아</sub></div>
</div>
</td>
<td align="center" width="33%" style="vertical-align:top;padding:0;">
<div style="width:100%;height:280px;border:1px solid #30363d;border-radius:10px;padding:12px;box-sizing:border-box;">
<a href="https://github.com/Youngwave1128">
<img src="https://avatars.githubusercontent.com/Youngwave1128?s=200" width="100" height="100" style="border-radius:50%;object-fit:cover;" alt="Youngwave1128"/>
</a>
<div style="margin-top:10px;"><b>Team Member</b></div>
<div><a href="https://github.com/Youngwave1128">@Youngwave1128</a></div>
<div><sub>조영현</sub></div>
</div>
</td>
</tr>
</table>

⸻

🛒 FedStock

데이터는 매장 안에, 혜택은 모두에게.
FedStock은 소규모 독립 소매점을 위한 연합학습 기반 수요 예측 및 발주 추천 시스템입니다.

대형 유통 체인과 달리 소규모 독립 소매점은 개별 매장의 판매 데이터가 부족해 정확한 수요 예측이 어렵습니다.
또한 경쟁 매장 간에는 매출, 상품 구성, 판매 패턴 등 영업 비밀 유출 우려로 데이터를 직접 공유하기 어렵습니다.

FedStock은 원본 판매 데이터를 매장 밖으로 내보내지 않고,
각 매장의 로컬 환경에서 학습한 모델 가중치와 차분 프라이버시가 적용된 Feature Importance만 교환하여
여러 매장이 협력하면서도 안전하게 AI 수요 예측 모델을 개선할 수 있도록 설계되었습니다.

⸻

Service Key Features

* 수요 예측: 매장별 판매 데이터를 기반으로 향후 상품 수요를 예측
* 발주 추천: 예측 판매량, 현재 재고, 안전 재고, 리드타임을 고려한 추천 발주량 제공
* 재고 점검: critical / warning / normal / overstock 상태로 재고 위험도 분류
* 프라이버시 보호 학습: 원본 판매 데이터는 매장 로컬에 보관하고, 서버에는 모델 정보만 전송
* 클러스터링 기반 연합학습: 유사한 판매 패턴을 가진 매장끼리 Bubble 단위로 학습
* 대시보드 제공: CSV 업로드, 예측 결과, 판매 흐름, 재고 상태, 발주 추천을 한 화면에서 확인

⸻

🧠 Core AI

FedStock은 Privacy-Adaptive Clustered Federated Learning(PA-CFL) 구조를 소상공인 수요 예측 도메인에 적용했습니다.

AI Pipeline

1. Local Feature Extraction
    * 각 매장이 로컬 환경에서 판매 데이터를 학습
    * XGBoost 기반 Feature Importance 추출
2. Differential Privacy
    * Feature Importance 벡터에 Laplace 노이즈 적용
    * 원본 데이터 및 민감한 판매 패턴 직접 노출 방지
3. Privacy-Adaptive Clustering
    * 노이즈가 적용된 Feature Importance 기반으로 유사 매장 클러스터링
    * Agglomerative Clustering 사용
    * 최적 클러스터 수 자동 결정
4. Bubble FedAvg
    * 전체 매장을 하나의 모델로 묶지 않고, 유사 매장 Bubble 단위로 FedAvg 수행
    * Non-IID 환경에서 글로벌 모델 성능 저하 문제 완화
5. Personalized Fine-tuning
    * 공통 Body(LSTM)는 공유
    * Head(FC Layer)는 매장별로 개인화 학습

⸻

## 📦 Repository

| Repo | Description | 담당 |
| --- | --- | --- |
| `Fedstock-AI` | 서버 AI, 클러스터링, Bubble FedAvg 집계, 모델 관리 | 류건우, 이은아 |
| `Fedstock-AI-Client` | 매장 로컬 AI / POS Agent, CSV 학습, DP 노이즈 추출, Flower Client | 류건우, 이은아, 김준우 |
| `FedStock-Frontend` | CSV 업로드, 수요 예측 대시보드, 재고 점검, 발주 추천 UI | 김준우 |
| `Fedstock-Backend` | 비즈니스 API, 인증, AI 서버 프록시, PostgreSQL 연동 | 안재현 |
| `Fedstock-Infra` | AWS 기반 Production 인프라, Terraform 모듈 구성 | 안재현 |
| `Fedstock-Data` | M5 Forecasting 데이터 전처리 파이프라인 | 문희진 |



📬 Contact

<p align="center">
  <a href="mailto:wogus3673@naver.com?subject=%5BFedStock%5D%20문의 - 안재현&body=안녕하세요%2C%20FedStock%20프로젝트에%20대해%20문의드립니다.%0A%0A- 성함%2F소속%3A%20%0A- 문의주제%3A%20%0A- 상세내용%3A%20%0A%0A감사합니다.">
    <img
      alt="Contact to FedStock"
      src="https://img.shields.io/badge/FedStock%20Contact-%EB%A9%94%EC%9D%BC%EB%A1%9C%20%EB%AC%B8%EC%9D%98-ff6b35?style=for-the-badge&logo=minutemailer&logoColor=white"
      height="28"
    />
  </a>
</p>

⸻

비고

이 프로젝트는 가천대학교 졸업작품으로 진행되었습니다.
