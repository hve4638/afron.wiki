# How to use

[release](https://github.com/hve4638/ai-front/releases)에서 최신 릴리즈를 가져올 수 있습니다.

- `ai-front_(version)_web.zip` : 웹 애플리케이션 파일
- `ai-front_(version)_win32_x64.zip` : Windows 데스크탑 어플리케이션

## 웹 어플리케이션

웹 어플리케이션 파일은 정적 호스팅을 통해 실행 할 수 있습니다.

로컬에서 사용하는 쉬운 방법중 하나는 python을 이용한 호스팅입니다.

1. [python](https://www.python.org) 설치
2. [release](https://github.com/hve4638/ai-front/releases)에서 최신 빌드를 다운로드
3. 압축을 풀고 해당 폴더에서 터미널을 열기
4. 터미널에 `python -m http.server` 입력해 웹서버 열기
5. 포트 번호를 확인하고 (일반적으로 8000) `http://localhost:포트`로 접속

**특징**
- CORS 정책에 의해 일부 공급자의 모델을 이용할 수 없습니다.
- 프롬프트 파일은 웹 어플리케이션 경로의 *prompts* 디렉토리에 담겨 있습니다.
- API키를 비롯한 데이터는 브라우저의 쿠키에 저장되며 브라우저의 쿠키 정리시 데이터는 사라집니다.

## Windows 데스크탑 어플리케이션

압축을 풀고 `AI Front.exe` 를 실행하여 이용할 수 있습니다.

관련 파일은 문서 폴더 내의 AIFront 폴더(*C:\Users\사용자명\Documents\AIFront*) 에 저장됩니다

**특징**
- 프롬프트 파일은 *prompts* 폴더에 저장됩니다
- API키를 비롯한 데이터는 *config.json*, *secret.json* 에 저장됩니다. **secret.json은 남에게 공유해서는 안됩니다.**