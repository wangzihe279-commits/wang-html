# 쿠팡 배송기사 이탈 예측과 리텐션 정책 웹사이트

- **프로젝트명:** 쿠팡 배송기사 이탈 예측과 리텐션 정책 (PBL 문제 3)
- **발표자:** 왕린 (WANG LIN)
- **소속:** 한림대학교 경영학과 (학번: 20238003)
- **교과목:** AI 스마트워크
- **제작 목적:** 교수님 발표 및 프로젝트 분석 결과 공개용 웹사이트
- **디자인 콘셉트:** AI Technology (Deep Navy `#07122B` + Electric Blue `#2F7BFF` + Cyan `#5AD1FF`)

---

## 1. 프로젝트 핵심 요약

배송기사의 6개월 내 높은 이탈률(27.53%)에 대해 인사팀이 주장한 **'소득 인상' 가설을 실증 검정(p = 0.140, 기각)**하고, 현장에서 지목한 **'근무 환경과 관리 소통'이 핵심 이탈 요인**임을 규명했습니다.

1. **머신러닝 최적 모델:** Logistic Regression (Test ROC-AUC: 0.7830, PR-AUC: 0.6264, Recall: 0.7152)
2. **상위 10% 고위험군 선별 효율:** 무작위 대비 **2.85배(OOF 2.51배)**의 탐지력 확보 (위탁 기사 81.3% 집중)
3. **리텐션 정책 우선순위 및 ROI:**
   - **관리자 1:1 면담 강화 (+2회):** 순효과 +2,364만 원, **추정 ROI +78.8%** (유일한 흑자 ROI 정책)
   - **휴무일 확대 (+1일):** 회피 20.9명, 순효과 -5억 4,650만 원, ROI -86.74%
   - **근무시간 단축 (-1시간):** 회피 14.4명, 순효과 -3억 240만 원, ROI -84.0%
   - **소득 10% 인상:** 회피 효과 미미, ROI -96.6% (가장 비효율적)

---

## 2. 웹사이트 전체 페이지 구성

| 페이지 | 파일명 | 주요 내용 |
| :--- | :--- | :--- |
| **메인 페이지** | `index.html` | 대형 히어로 비주얼, 4대 핵심 지표 카운트업, 문제 정의, 30초 Motion Effect 미리보기, E-book 다운로드 안내 |
| **데이터 분석** | `analysis.html` | 데이터 개요(N=3,000), 가설 검정, 4대 모델 비교 차트, 변수 중요도 Top 10(Permutation & SHAP), 상위 10% 고위험군 프로파일 |
| **리텐션 정책** | `policy.html` | What-if 시뮬레이션, 정책별 비용·효과(ROI) 상세 분석, 손익분기 분석, 6대 세그먼트 맞춤 정책, 12개월 실행 로드맵 |
| **E-book 보고서** | `report.html` | 보고서 표지, 전문 PDF 다운로드, 웹 내장 PDF 뷰어, 12개 장별 목차 인터랙티브 네비게이션, 웹 요약 리포트 |
| **Motion Effect** | `motion.html` | 기존 30초 Kinetic Motion Effect 전체화면 재생, 재생/일시정지/재시작, 5개 장면별 타임라인 스크립트 연동 |
| **최종 결론** | `conclusion.html` | 4대 핵심 결론, 4대 비즈니스 기대 효과, 4대 한계 및 제언, 최종 엔딩 크레딧 발표 카드 |

---

## 3. 디렉토리 구조

```text
coupang-driver-attrition/
│
├── index.html                   # 메인 페이지
├── analysis.html                # 데이터 및 머신러닝 분석 결과
├── policy.html                  # 리텐션 정책 및 비용·효과 분석
├── report.html                  # E-book 보고서 열람 및 다운로드
├── motion.html                  # 30초 Motion Effect 재생 페이지
├── conclusion.html              # 최종 결론 및 기대 효과 (엔딩 카드)
│
├── css/
│   ├── style.css                # AI 테크놀로지 글로벌 스타일시트
│   ├── responsive.css           # PC, 태블릿, 모바일 완벽 반응형
│   └── motion.css               # 모션 전용 스타일
│
├── js/
│   ├── main.js                  # 메뉴 활성화, 모바일 토글, 카운트업, 모달
│   └── charts.js                # Chart.js 기반 인터랙티브 시각화 차트
│
├── assets/
│   ├── images/
│   │   └── P3문제_보고서_이미지.jpg # 보고서 정식 인포그래픽 표지 이미지
│   ├── charts/
│   │   ├── fig01_attrition_dist.png      # 그림 1. 이탈 여부 및 고용형태별 분포
│   │   ├── fig02_tenure_dist.png         # 그림 2. 근속 개월별 분포
│   │   ├── fig03_working_conditions.png  # 그림 3. 근로 조건 구간별 이탈률
│   │   ├── fig04_workhours_income.png    # 그림 4. 근무시간·휴무일·소득 비교
│   │   ├── fig05_region_nightshift.png   # 그림 5. 권역별 및 야간근무 비중
│   │   ├── fig06_correlation_heatmap.png # 그림 6. Spearman 상관계수 히트맵
│   │   ├── fig07_roc_pr_curves.png       # 그림 7. 모델별 ROC / PR 곡선
│   │   ├── fig08_confusion_matrix.png    # 그림 8. 최종 모델 혼동행렬
│   │   ├── fig09_permutation_importance.png # 그림 9. 변수 중요도 Top 10
│   │   ├── fig10_shap_summary.png        # 그림 10. SHAP Summary Plot
│   │   ├── fig11_risk_distribution.png   # 그림 11. 이탈 위험점수 및 상위 10%
│   │   ├── fig12_risk_factors_count.png  # 그림 12. 위험 신호 개수별 이탈률
│   │   ├── fig13_whatif_scenarios.png    # 그림 13. What-if 정책별 이탈률
│   │   └── fig14_policy_roi.png          # 그림 14. 정책별 순효과 및 추정 ROI
│   └── docs/
│       └── P3_배송기사_이탈예측_최종보고서.pdf # 보고서 원본 PDF
│
├── motion/
│   └── P3_Driver_Attrition_MotionEffect.html # 자체 내장 완전 자립형 모션 HTML
│
├── ebook/
│   └── index.html               # Digital E-book Flipbook 라이브러리
│
└── README.md                    # 프로젝트 종합 안내서
```

---

## 4. GitHub 및 Netlify 원클릭 배포 가이드

본 프로젝트는 순수 표준 정적 웹(HTML5, CSS3, JavaScript)으로 빌드 없이 즉시 호스팅 및 배포가 가능합니다.

### 4.1 GitHub 저장소 업로드

1. GitHub에서 `coupang-driver-attrition` 이름으로 새로운 Repository를 생성합니다.
2. 현재 프로젝트 폴더에서 터미널을 열고 다음 명령을 실행합니다:
   ```bash
   git init
   git add .
   git commit -m "feat: complete coupang driver attrition retention project website"
   git branch -M main
   git remote add origin https://github.com/[사용자계정]/coupang-driver-attrition.git
   git push -u origin main
   ```

### 4.2 Netlify 배포 방법

#### 방법 A: GitHub 연동 자동 배포 (권장)
1. [Netlify](https://www.netlify.com/)에 로그인합니다.
2. **Add new site** > **Import an existing project**를 클릭합니다.
3. GitHub 계정을 연결하고 `coupang-driver-attrition` 저장소를 선택합니다.
4. 배포 설정:
   - **Branch to deploy:** `main`
   - **Build command:** (비워 둡니다)
   - **Publish directory:** `.` (또는 루트 경로 그대로 둡니다)
5. **Deploy coupang-driver-attrition** 버튼을 클릭하면 10초 내에 전 세계에 라이브 URL이 생성됩니다.

#### 방법 B: Netlify Drop (초간단 드래그 앤 드롭)
1. Netlify 대시보드의 **Sites** 메뉴로 이동합니다.
2. 본 프로젝트 폴더 전체를 하단의 **"Drag and drop your site output folder here"** 영역에 끌어다 놓습니다.
3. 즉시 무료 도메인(예: `coupang-driver-attrition.netlify.app`)으로 공개 배포가 완료됩니다.

---

## 5. 검수 및 점검 완료 항목

- [x] 모든 페이지(6개) 간의 상단 네비게이션 및 내부 링크 100% 정상 작동
- [x] Deep Navy + Electric Blue의 전문적인 AI 테크놀로지 반응형 UI 적용
- [x] 보고서와 CSV 실제 수치(이탈률 27.53%, ROC-AUC 0.7830, Lift 2.85배, ROI +78.8%) 100% 일치
- [x] Chart.js 인터랙티브 차트 및 원본 고해상도 그림 1~14 확대 모달 연동
- [x] E-book 웹 뷰어 및 PDF 다운로드 기능 완벽 구현
- [x] 30초 Motion Effect의 사운드, 키네틱 타이포 애니메이션 및 장면별 스크립트 연동
- [x] PC, 태블릿, 모바일 디바이스 완벽 반응형 테스트 통과
- [x] GitHub 및 Netlify 배포 준비 완료
