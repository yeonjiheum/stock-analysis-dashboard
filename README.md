# 미국 주식 저평가 분석 대시보드

S&P 500 종목을 분석하여 저평가된 주식을 찾아주는 웹 애플리케이션입니다.

## 주요 기능

- **S&P 500 전체 종목 분석**: 최대 500개 종목 분석 가능
- **저평가 점수 계산**: PER, ROE, PBR, 주가 비율을 종합한 점수 (0~100점)
- **실시간 데이터**: Yahoo Finance API를 통한 실시간 주가 및 재무 지표
- **상세 차트**: 주가 차트 및 재무 지표 추이 그래프
- **검색 기능**: 종목명 또는 티커로 검색

## 점수 평가 기준

- **PER 점수 (0~40점)**: 낮을수록 좋음
- **ROE 점수 (0~40점)**: 높을수록 좋음
- **PBR 점수 (0~10점)**: 낮을수록 좋음
- **주가 비율 점수 (0~10점)**: 5년 평균 대비 낮을수록 좋음

## 로컬 실행 방법

1. 필요한 패키지 설치:
```bash
pip install -r requirements.txt
```

2. 앱 실행:
```bash
streamlit run app.py
```

## 배포 방법 (Streamlit Cloud)

### 1. GitHub에 코드 업로드

1. GitHub 계정이 없다면 [GitHub](https://github.com)에서 계정 생성
2. 새 저장소 생성 (예: `stock-analysis-dashboard`)
3. 다음 명령어로 코드 업로드:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/사용자명/저장소명.git
git push -u origin main
```

### 2. Streamlit Cloud에 배포

1. [Streamlit Cloud](https://streamlit.io/cloud) 접속
2. "Sign up" 또는 "Sign in" 클릭 (GitHub 계정으로 로그인)
3. "New app" 클릭
4. 다음 정보 입력:
   - **Repository**: 방금 만든 GitHub 저장소 선택
   - **Branch**: `main` 선택
   - **Main file path**: `app.py` 입력
5. "Deploy!" 클릭

배포가 완료되면 자동으로 생성된 URL로 접속할 수 있습니다!

## 주의사항

- Yahoo Finance API는 무료이지만, 과도한 요청 시 제한될 수 있습니다
- 데이터 로드 시간은 종목 수에 따라 다릅니다 (500개 종목 기준 약 5~10분 소요)
- 인터넷 연결이 필요합니다

## 라이선스

이 프로젝트는 개인 사용 목적으로 제작되었습니다.
