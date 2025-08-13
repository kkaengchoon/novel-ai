# Novel AI (OpenLLM 기반 소설 생성 AI)

본 프로젝트는 OpenLLM을 활용해 다양한 스타일의 소설을 자동으로 생성하는 AI 애플리케이션입니다.

## 주요 기능
- 프롬프트에 따라 소설의 시작 부분을 생성
- 장르, 분위기, 등장인물 설정 가능
- 생성된 텍스트를 파일로 저장

## 요구 사항
- Python 3.8 이상
- OpenLLM 패키지
- Git

## 설치 및 실행 방법

1. 저장소 클론
   ```powershell
   git clone https://github.com/사용자/novel-ai.git
   cd novel-ai
   ```

2. 가상환경 생성 및 활성화
   ```powershell
   python -m venv .venv; .\.venv\Scripts\Activate.ps1
   ```

3. 의존성 설치
   ```powershell
   pip install -r requirements.txt
   ```

4. 모델 다운로드 및 설정
   ```powershell
   # OpenLLM 명령어 예시
   openllm download llama2
   ```

5. 소설 생성 실행
   ```powershell
   python main.py --prompt "어두운 판타지 모험을 시작하며..." --genre fantasy --length 1000
   ```

## 프로젝트 구조

```
novel-ai/
├── main.py            # 실행 스크립트
├── llm_model.py       # OpenLLM 모델 로드 및 인터페이스
├── prompts/           # 프롬프트 템플릿
├── output/            # 생성된 소설 저장 디렉터리
└── README.md          # 프로젝트 소개
```

## 기여
버그 제보 및 기능 제안은 이슈를 통해 환영합니다.

## 라이선스
MIT 라이선스
